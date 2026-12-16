<script lang="ts">
  import { getVersion } from "@tauri-apps/api/app";
  import { invoke } from "@tauri-apps/api/core";
  import { getCurrentWindow } from "@tauri-apps/api/window";
  import { relaunch } from "@tauri-apps/plugin-process";
  import { openUrl } from "@tauri-apps/plugin-opener";
import { check, type Update } from "@tauri-apps/plugin-updater";
  import { onMount, untrack } from "svelte";
  import { ScrollArea } from "$lib/components/ui/scroll-area";
  import { Spinner } from "$lib/components/ui/spinner";
  import { Minus, Square, X } from "lucide-svelte";
  import Ghost from "$lib/Ghost.svelte";

  type LaunchGame = "lol" | "lor" | "valorant" | "lion" | "riotClient";
  type PresenceStatus = "chat" | "offline" | "mobile";
  type StartupStatus = "chat" | "offline" | "mobile" | "last";
  type AppTab = "launch" | "presence" | "utility" | "debug";
  type UpdatePhase = "idle" | "checking" | "current" | "downloading" | "ready" | "installing" | "error";
  type HealthState = "waiting" | "ready" | "active" | "warning" | "error";
  type LogCategory = "config" | "chat" | "launch" | "error" | "system";
  type LogLevel = "info" | "warn" | "error";

  type HealthStep = {
    key: string;
    label: string;
    state: HealthState;
    detail: string;
  };

  type ConnectionHealth = {
    configProxy: HealthStep;
    configPatched: HealthStep;
    chatServer: HealthStep;
    tlsConnected: HealthStep;
    xmppActive: HealthStep;
    activeConnections: number;
    reconnectAttempts: number;
  };

  type LogEntry = {
    timestamp: string;
    level: LogLevel;
    category: LogCategory;
    message: string;
  };

  type StreamEvent = {
    timestamp: string;
    direction: string;
    bytes: number;
    preview: string;
  };

  type LcuApiResponse = {
    method: string;
    endpoint: string;
    url: string;
    port: number;
    status: number;
    ok: boolean;
    body: unknown | null;
    text: string;
  };

  type PreflightReport = {
    ok: boolean;
    checks: Array<{ label: string; ok: boolean; detail: string }>;
  };

  type AppSnapshot = {
    running: boolean;
    enabled: boolean;
    safeMode: boolean;
    helperFriend: boolean;
    autoAccept: boolean;
    autoAcceptDelayMs: number;
    autoAcceptState: string;
    leagueClientState: string;
    discordWebhookUrl: string;
    status: PresenceStatus;
    startupStatus: StartupStatus;
    connectToMuc: boolean;
    health: ConnectionHealth;
    chatPort: number | null;
    configPort: number | null;
    riotChatHost: string | null;
    riotChatPort: number | null;
    riotClientPath: string | null;
    activeGame: LaunchGame | null;
    activeGameLabel: string | null;
    logs: LogEntry[];
    streamEvents: StreamEvent[];
  };

  const games: Array<{ id: LaunchGame; label: string; hint: string }> = [
    { id: "lol", label: "League of Legends", hint: "league_of_legends" },
    { id: "valorant", label: "VALORANT", hint: "valorant" },
    { id: "lor", label: "Legends of Runeterra", hint: "bacon" },
    { id: "lion", label: "2XKO", hint: "lion" },
    { id: "riotClient", label: "Riot Client only", hint: "—" }
  ];

  const tabs: Array<{ id: AppTab; label: string; href: string }> = [
    { id: "launch", label: "Launch", href: "/" },
    { id: "presence", label: "Presence", href: "/presence" },
    { id: "utility", label: "Utility", href: "/utility" },
    { id: "debug", label: "Debug", href: "/debug" }
  ];

  const statuses: Array<{ id: PresenceStatus; label: string }> = [
    { id: "offline", label: "Offline" },
    { id: "mobile", label: "Mobile" },
    { id: "chat", label: "Online" }
  ];

  const startupStatuses: Array<{ id: StartupStatus; label: string }> = [
    { id: "last", label: "Remember Last" },
    { id: "offline", label: "Offline" },
    { id: "mobile", label: "Mobile" },
    { id: "chat", label: "Online" }
  ];

  const lcuMethods = ["GET", "POST", "PUT", "PATCH", "DELETE"];
  const lcuEndpoints: Array<{ path: string; label: string }> = [
    { path: "/lol-summoner/v1/current-summoner", label: "Current Summoner" },
    { path: "/lol-chat/v1/me", label: "Chat Me" },
    { path: "/lol-chat/v1/friends", label: "Friends" },
    { path: "/lol-gameflow/v1/gameflow-phase", label: "Gameflow Phase" },
    { path: "/lol-gameflow/v1/session", label: "Gameflow Session" },
    { path: "/lol-champ-select/v1/session", label: "Champ Select Session" },
    { path: "/lol-lobby/v2/lobby", label: "Lobby" },
    { path: "/lol-login/v1/session", label: "Login Session" },
    { path: "/lol-platform-config/v1/namespaces", label: "Platform Config Namespaces" },
    { path: "/lol-store/v1/wallet", label: "Wallet" },
    { path: "/riotclient/region-locale", label: "Region Locale" },
    { path: "/riotclient/ux-state", label: "Riot UX State" }
  ];

  let snapshot = $state<AppSnapshot>({
    running: false,
    enabled: true,
    safeMode: false,
    helperFriend: false,
    autoAccept: false,
    autoAcceptDelayMs: 2000,
    autoAcceptState: "Disabled",
    leagueClientState: "Stopped",
    discordWebhookUrl: "",
    status: "offline",
    startupStatus: "last",
    connectToMuc: true,
    health: emptyHealth(),
    chatPort: null,
    configPort: null,
    riotChatHost: null,
    riotChatPort: null,
    riotClientPath: null,
    activeGame: null,
    activeGameLabel: null,
    logs: [],
    streamEvents: []
  });
  let selectedGame = $state<LaunchGame>("lol");
  let launchGame = $state(true);
  let pendingActions = $state(0);
  let error = $state("");
  let refreshError = $state("");
  let notice = $state("");
  let logFilter = $state<"all" | LogCategory>("all");
  let preflightReport = $state<PreflightReport | null>(null);
  let riotRestartDialogOpen = $state(false);
  let pendingRiotProcesses = $state<string[]>([]);
  let streamAutoScroll = $state(true);
  let streamLogElement = $state<HTMLDivElement | null>(null);
  let lcuMethod = $state("GET");
  let lcuEndpoint = $state("/lol-summoner/v1/current-summoner");
  let lcuBody = $state("");
  let lcuResponse = $state<LcuApiResponse | null>(null);
  let appVersion = $state("");
  let updatePhase = $state<UpdatePhase>("idle");
  let updateVersion = $state("");
  let updateDownloaded = $state(0);
  let updateTotal = $state(0);
  let updateError = $state("");
  let updateNotes = $state<string[]>([]);
  let updateDismissed = $state(false);
  let updateConfirmOpen = $state(false);
  let pendingUpdate: Update | null = null;
  let lastStreamEventCount = 0;
  let snapshotRequestId = 0;
  let launchFormInitialized = false;
  let busy = $derived(pendingActions > 0);
  const appWindow =
    typeof window !== "undefined" && "__TAURI_INTERNALS__" in window ? getCurrentWindow() : null;
  let { activeTab = "launch" } = $props<{ activeTab?: AppTab }>();

  onMount(() => {
    restoreLaunchForm();
    void loadAppVersion();
    void refresh();
    void checkForUpdates();
    const interval = window.setInterval(() => void refresh(), 1500);
    // Long sessions still hear about new versions.
    const updateInterval = window.setInterval(() => {
      if (updatePhase === "idle" || updatePhase === "current") {
        void checkForUpdates();
      }
    }, 4 * 60 * 60 * 1000);
    return () => {
      window.clearInterval(interval);
      window.clearInterval(updateInterval);
    };
  });

  // Logs only come down while Debug is open, so fetch them as soon as it opens.
  $effect(() => {
    if (activeTab === "debug") {
      untrack(() => void refresh());
    }
  });

  function runAction(action: () => Promise<void>, recover?: () => void) {
    void action().catch(() => {
      // `call` already surfaced the error in the UI; keep event handlers settled.
      recover?.();
    });
  }

  function toggleChecked(input: HTMLInputElement, currentValue: boolean, action: (checked: boolean) => Promise<void>) {
    const checked = input.checked;
    runAction(() => action(checked), () => {
      input.checked = currentValue;
    });
  }

  async function loadAppVersion() {
    if (!appWindow) {
      return;
    }
    try {
      appVersion = await getVersion();
    } catch {
      appVersion = "";
    }
  }

  async function call<T>(action: () => Promise<T>) {
    pendingActions += 1;
    error = "";
    refreshError = "";
    notice = "";
    try {
      return await action();
    } catch (err) {
      error = err instanceof Error ? err.message : String(err);
      throw err;
    } finally {
      pendingActions = Math.max(0, pendingActions - 1);
    }
  }

  async function refresh() {
    if (pendingActions > 0) {
      return;
    }
    const requestId = ++snapshotRequestId;
    try {
      const nextSnapshot = await invoke<AppSnapshot>("get_snapshot", { includeDebug: activeTab === "debug" });
      if (requestId === snapshotRequestId) {
        snapshot = nextSnapshot;
        syncLaunchFormFromSnapshot(nextSnapshot);
        scrollStreamIfNeeded();
        refreshError = "";
      }
    } catch (err) {
      if (requestId === snapshotRequestId) {
        refreshError = err instanceof Error ? err.message : String(err);
      }
    }
  }

  async function checkForUpdates(manual = false) {
    if (!appWindow || updateBusy()) {
      if (manual && !appWindow) {
        notice = "Updates only work in the installed app.";
      }
      return;
    }
    updatePhase = "checking";
    updateError = "";
    try {
      const found = await check();
      if (!found) {
        updatePhase = "current";
        if (manual) {
          notice = `You're on the latest version (${appVersion}).`;
        }
        return;
      }
      pendingUpdate = found;
      updateVersion = found.version;
      updateNotes = parseReleaseNotes(found.body);
      updateDismissed = false;
      await downloadUpdate();
    } catch (err) {
      updatePhase = manual ? "error" : "idle";
      updateError = errorText(err);
      if (manual) {
        updateDismissed = false;
      }
    }
  }

  async function downloadUpdate() {
    const update = pendingUpdate;
    if (!update) {
      return;
    }
    updatePhase = "downloading";
    updateError = "";
    updateDownloaded = 0;
    updateTotal = 0;
    try {
      await update.download((event) => {
        if (event.event === "Started") {
          updateTotal = event.data.contentLength ?? 0;
        } else if (event.event === "Progress") {
          updateDownloaded += event.data.chunkLength;
        }
      });
      updatePhase = "ready";
    } catch (err) {
      updatePhase = "error";
      updateError = errorText(err);
      updateDismissed = false;
    }
  }

  function requestUpdateInstall() {
    if (snapshot.running) {
      updateConfirmOpen = true;
      return;
    }
    void installUpdate();
  }

  async function installUpdate() {
    const update = pendingUpdate;
    updateConfirmOpen = false;
    if (!update) {
      return;
    }
    updatePhase = "installing";
    try {
      if (snapshot.running) {
        snapshot = await invoke<AppSnapshot>("stop_deceive");
      }
      // On Windows the installer closes Ghosty here and reopens it when it's done.
      await update.install();
      await relaunch();
    } catch (err) {
      updatePhase = "error";
      updateError = errorText(err);
      updateDismissed = false;
    }
  }

  function retryUpdate() {
    if (pendingUpdate) {
      void downloadUpdate();
    } else {
      void checkForUpdates(true);
    }
  }

  // Release notes come from CHANGELOG.md through the release workflow. Only the
  // bullet points above the `---` line are meant for this card.
  function parseReleaseNotes(body?: string) {
    if (!body) {
      return [];
    }
    const [notes] = body.split(/^---\s*$/m);
    return notes
      .split(/\r?\n/)
      .map((line) => line.trim())
      .filter((line) => /^[-*]\s+/.test(line))
      .map((line) => line.replace(/^[-*]\s+/, "").replace(/\*\*|__|`/g, ""))
      .slice(0, 6);
  }

  function openReleasePage() {
    void openUrl(`https://github.com/steele123/ghosty/releases/tag/app-v${updateVersion}`).catch((err) => {
      error = `Couldn't open the release page: ${errorText(err)}`;
    });
  }

  function updateBusy() {
    return updatePhase === "checking" || updatePhase === "downloading" || updatePhase === "installing";
  }

  function updatePercent() {
    return updateTotal > 0 ? Math.min(100, Math.round((updateDownloaded / updateTotal) * 100)) : null;
  }

  function formatMegabytes(bytes: number) {
    return `${(bytes / 1024 / 1024).toFixed(1)} MB`;
  }

  function errorText(err: unknown) {
    return err instanceof Error ? err.message : String(err);
  }

  async function updateSnapshot(action: () => Promise<AppSnapshot>) {
    const requestId = ++snapshotRequestId;
    const nextSnapshot = await call(action);
    if (requestId === snapshotRequestId) {
      snapshot = nextSnapshot;
      syncLaunchFormFromSnapshot(nextSnapshot);
      scrollStreamIfNeeded();
    }
  }

  async function start() {
    persistLaunchForm();
    const runningRiotProcesses = await call(() => invoke<string[]>("running_riot_processes"));
    if (runningRiotProcesses.length) {
      pendingRiotProcesses = runningRiotProcesses;
      riotRestartDialogOpen = true;
      return;
    }
    await startProxy();
  }

  async function startProxy() {
    await updateSnapshot(() =>
      invoke<AppSnapshot>("start_deceive", {
        game: selectedGame,
        gamePatchline: "live",
        riotClientParams: null,
        gameParams: null,
        launchGame
      })
    );
  }

  async function confirmRiotRestart() {
    riotRestartDialogOpen = false;
    pendingRiotProcesses = [];
    await updateSnapshot(() => invoke<AppSnapshot>("kill_riot_processes"));
    await startProxy();
  }

  function cancelRiotRestart() {
    riotRestartDialogOpen = false;
    pendingRiotProcesses = [];
    notice = "Start cancelled. Stop Riot Client first or allow Ghosty to restart it.";
  }

  function handleWindowKeydown(event: KeyboardEvent) {
    if (riotRestartDialogOpen && event.key === "Escape" && !busy) {
      cancelRiotRestart();
    }
    if (updateConfirmOpen && event.key === "Escape") {
      updateConfirmOpen = false;
    }
  }

  async function stop() {
    await updateSnapshot(() => invoke<AppSnapshot>("stop_deceive"));
  }

  async function cleanRestart() {
    persistLaunchForm();
    await updateSnapshot(() =>
      invoke<AppSnapshot>("clean_restart", {
        game: selectedGame,
        gamePatchline: "live",
        riotClientParams: null,
        gameParams: null,
        launchGame
      })
    );
  }

  async function runPreflight() {
    const report = await call(() => invoke<PreflightReport>("run_preflight"));
    preflightReport = report;
    if (report.ok) {
      notice = "Preflight checks passed.";
    } else {
      const failed = report.checks.filter((check) => !check.ok).map((check) => check.label).join(", ");
      error = `Preflight failed: ${failed}`;
    }
  }

  async function setStatus(status: PresenceStatus) {
    await updateSnapshot(() => invoke<AppSnapshot>("set_presence_status", { status }));
  }

  async function setStartupStatus(startupStatus: StartupStatus) {
    await updateSnapshot(() => invoke<AppSnapshot>("set_startup_status", { startupStatus }));
  }

  async function setEnabled(enabled: boolean) {
    await updateSnapshot(() => invoke<AppSnapshot>("set_enabled", { enabled }));
  }

  async function setSafeMode(safeMode: boolean) {
    await updateSnapshot(() => invoke<AppSnapshot>("set_safe_mode", { safeMode }));
  }

  async function setHelperFriend(helperFriend: boolean) {
    await updateSnapshot(() => invoke<AppSnapshot>("set_helper_friend", { helperFriend }));
  }

  async function setAutoAccept(autoAccept: boolean) {
    await updateSnapshot(() => invoke<AppSnapshot>("set_auto_accept", { autoAccept }));
  }

  async function setAutoAcceptDelayMs(delayMs: number) {
    await updateSnapshot(() => invoke<AppSnapshot>("set_auto_accept_delay_ms", { delayMs }));
  }

  async function setDiscordWebhookUrl(url: string) {
    await updateSnapshot(() => invoke<AppSnapshot>("set_discord_webhook_url", { url }));
  }

  async function setConnectToMuc(connectToMuc: boolean) {
    await updateSnapshot(() => invoke<AppSnapshot>("set_connect_to_muc", { connectToMuc }));
  }

  async function locate() {
    const requestId = ++snapshotRequestId;
    const path = await call(() => invoke<string | null>("locate_riot_client"));
    if (requestId === snapshotRequestId) {
      snapshot.riotClientPath = path;
    }
  }

  async function killRiot() {
    await updateSnapshot(() => invoke<AppSnapshot>("kill_riot_processes"));
  }

  async function copyLogs() {
    const text = snapshot.logs
      .map((line) => `[${line.timestamp}] ${line.level.toUpperCase()} ${line.category}: ${line.message}`)
      .join("\n");
    await call(async () => {
      await navigator.clipboard.writeText(text);
      notice = snapshot.logs.length ? "Copied logs to clipboard." : "Copied empty log buffer.";
    });
  }

  async function copyStreamEvents() {
    const text = snapshot.streamEvents
      .map((event) => `[${event.timestamp}] ${event.direction} ${event.bytes} bytes: ${event.preview}`)
      .join("\n");
    await call(async () => {
      await navigator.clipboard.writeText(text);
      notice = snapshot.streamEvents.length ? "Copied event stream to clipboard." : "Copied empty event stream.";
    });
  }

  async function callLcuApi() {
    let body: unknown | null;
    try {
      body = parseLcuBody();
    } catch (err) {
      error = err instanceof Error ? err.message : String(err);
      throw err;
    }
    const response = await call(() =>
      invoke<LcuApiResponse>("call_lcu_api", {
        method: lcuMethod,
        endpoint: lcuEndpoint,
        body
      })
    );
    if (response) {
      lcuResponse = response;
      notice = response.ok ? `League Client API returned ${response.status}.` : `League Client API returned HTTP ${response.status}.`;
    }
  }

  function minimizeWindow() {
    void appWindow?.minimize();
  }

  function toggleMaximizeWindow() {
    void appWindow?.toggleMaximize();
  }

  function closeWindow() {
    void appWindow?.close();
  }

  function emptyHealth(): ConnectionHealth {
    const step = (key: string, label: string): HealthStep => ({
      key,
      label,
      state: "waiting",
      detail: "Waiting"
    });
    return {
      configProxy: step("configProxy", "Config proxy"),
      configPatched: step("configPatched", "Config patched"),
      chatServer: step("chatServer", "Chat server"),
      tlsConnected: step("tlsConnected", "TLS connected"),
      xmppActive: step("xmppActive", "XMPP active"),
      activeConnections: 0,
      reconnectAttempts: 0
    };
  }

  function healthSteps(health: ConnectionHealth) {
    const steps = [
      health.configProxy,
      health.configPatched,
      health.chatServer,
      health.tlsConnected,
      health.xmppActive
    ];
    if (health.activeConnections > 0) {
      return steps;
    }
    return steps.map((step) => {
      if (step.state !== "active" || (step.key !== "tlsConnected" && step.key !== "xmppActive")) {
        return step;
      }
      return {
        ...step,
        state: "ready" as HealthState,
        detail: step.key === "tlsConnected" ? "Waiting for Riot Client connection" : "Waiting for Riot chat traffic"
      };
    });
  }

  function filteredLogs() {
    const logs = logFilter === "all" ? snapshot.logs : snapshot.logs.filter((line) => line.category === logFilter);
    return logs.slice().reverse();
  }

  function streamEvents() {
    return snapshot.streamEvents.slice().reverse();
  }

  function toggleStreamAutoScroll() {
    streamAutoScroll = !streamAutoScroll;
    if (streamAutoScroll) {
      scrollStreamToLatest();
    }
  }

  function scrollStreamIfNeeded() {
    const nextCount = snapshot.streamEvents.length;
    const hasNewEvents = nextCount !== lastStreamEventCount;
    lastStreamEventCount = nextCount;
    if (streamAutoScroll && hasNewEvents) {
      window.requestAnimationFrame(scrollStreamToLatest);
    }
  }

  function scrollStreamToLatest() {
    if (streamLogElement) {
      streamLogElement.scrollTop = 0;
    }
  }

  function moodCaption() {
    if (!snapshot.running) {
      return { title: "Napping", line: "Press Start on Launch to wake me up." };
    }
    if (!snapshot.enabled) {
      return { title: "Not hiding", line: "Masking is off, friends see your real status." };
    }
    switch (snapshot.status) {
      case "chat":
        return { title: "Online", line: "Friends can see you." };
      case "mobile":
        return { title: "On mobile", line: "Friends think you're on your phone." };
      default:
        return { title: "Invisible", line: "Shh. Nobody can see you." };
    }
  }

  function presenceLabel(status: PresenceStatus) {
    return statuses.find((item) => item.id === status)?.label ?? status;
  }

  function leagueClientStateLabel() {
    return snapshot.leagueClientState || "Unavailable";
  }

  function autoAcceptDelayLabel(delayMs: number) {
    return `${(delayMs / 1000).toFixed(delayMs % 1000 === 0 ? 0 : 1)}s`;
  }

  function parseDelayInput(value: string) {
    const parsed = Number.parseInt(value, 10);
    if (Number.isNaN(parsed)) {
      return snapshot.autoAcceptDelayMs;
    }
    return Math.max(0, Math.min(10000, parsed));
  }

  function lcuResponseText() {
    if (!lcuResponse) {
      return "";
    }
    if (lcuResponse.body !== null) {
      return JSON.stringify(lcuResponse.body, null, 2);
    }
    return lcuResponse.text;
  }

  function parseLcuBody() {
    if (lcuMethod === "GET" || lcuMethod === "DELETE" || !lcuBody.trim()) {
      return null;
    }
    try {
      return JSON.parse(lcuBody);
    } catch (err) {
      throw new Error(`Body must be valid JSON: ${err instanceof Error ? err.message : String(err)}`);
    }
  }

  function selectGame(game: LaunchGame) {
    selectedGame = game;
    persistLaunchForm();
  }

  function updateLaunchGame(value: boolean) {
    launchGame = value;
    persistLaunchForm();
  }

  function restoreLaunchForm() {
    const savedGame = readLaunchGame(readStoredLaunchValue("selectedGame"));
    if (savedGame) {
      selectedGame = savedGame;
    }
    launchGame = readStoredLaunchValue("launchGame") !== "false";
  }

  function syncLaunchFormFromSnapshot(nextSnapshot: AppSnapshot) {
    if (launchFormInitialized) {
      return;
    }
    launchFormInitialized = true;
    if (nextSnapshot.activeGame) {
      selectedGame = nextSnapshot.activeGame;
    }
  }

  function persistLaunchForm() {
    writeStoredLaunchValue("selectedGame", selectedGame);
    writeStoredLaunchValue("launchGame", String(launchGame));
  }

  function readLaunchGame(value: string | null): LaunchGame | null {
    return games.some((game) => game.id === value) ? (value as LaunchGame) : null;
  }

  function readStoredLaunchValue(key: string) {
    try {
      return localStorage.getItem(`ghosty.launch.${key}`);
    } catch {
      return null;
    }
  }

  function writeStoredLaunchValue(key: string, value: string) {
    try {
      localStorage.setItem(`ghosty.launch.${key}`, value);
    } catch {
      // Launching should not depend on browser storage being writable.
    }
  }
</script>

<svelte:head>
  <title>Ghosty</title>
</svelte:head>

<svelte:window onkeydown={handleWindowKeydown} />

<header class="titlebar">
  <div class="drag" data-tauri-drag-region ondblclick={toggleMaximizeWindow} role="presentation">
  <div class="brand" data-tauri-drag-region>
    <img src="/icon.png" alt="" data-tauri-drag-region />
    <span data-tauri-drag-region>Ghosty</span>
    {#if appVersion}
      <button class="version" title="Check for updates" disabled={updateBusy()} onclick={() => void checkForUpdates(true)}>
        {updatePhase === "checking" ? "Checking…" : appVersion}
      </button>
    {/if}
    {#if updateDismissed && (updatePhase === "ready" || updatePhase === "error")}
      <button class="update-pill" onclick={() => (updateDismissed = false)}>
        {updatePhase === "ready" ? `Update to ${updateVersion}` : "Update failed"}
      </button>
    {/if}
  </div>
  <div class="statusline" data-tauri-drag-region>
    <span class="stat" data-tone={snapshot.running ? "good" : "off"} data-tauri-drag-region>
      Proxy {snapshot.running ? "running" : "stopped"}
    </span>
    <span class="stat" data-tone={snapshot.status === "chat" ? "good" : snapshot.status === "mobile" ? "info" : "off"} data-tauri-drag-region>
      Showing {presenceLabel(snapshot.status).toLowerCase()}
    </span>
    <span class="stat client" data-tauri-drag-region title={leagueClientStateLabel()}>
      Client: {leagueClientStateLabel()}
    </span>
  </div>
  </div>
  <div class="window-controls">
    <button class="winbtn" title="Minimize" onclick={minimizeWindow}><Minus size={14} strokeWidth={1.5} /></button>
    <button class="winbtn" title="Maximize" onclick={toggleMaximizeWindow}><Square size={11} strokeWidth={1.5} /></button>
    <button class="winbtn close" title="Close" onclick={closeWindow}><X size={15} strokeWidth={1.5} /></button>
  </div>
</header>

{#if riotRestartDialogOpen}
  <div class="dialog-overlay">
    <div class="dialog" role="dialog" aria-modal="true" aria-labelledby="riot-restart-title" aria-describedby="riot-restart-description">
      <h2 id="riot-restart-title">Riot Client is already open</h2>
      <p id="riot-restart-description">
        Ghosty has to launch Riot Client itself so chat goes through the local proxy. It will close these first:
      </p>
      <ul class="process-list">
        {#each pendingRiotProcesses as process}
          <li>{process}</li>
        {/each}
      </ul>
      <div class="dialog-actions">
        <button class="btn" disabled={busy} onclick={cancelRiotRestart}>Cancel</button>
        <button class="btn danger" disabled={busy} onclick={() => runAction(confirmRiotRestart)}>Close them and start</button>
      </div>
    </div>
  </div>
{/if}

{#if updateConfirmOpen}
  <div class="dialog-overlay">
    <div class="dialog" role="dialog" aria-modal="true" aria-labelledby="update-title" aria-describedby="update-description">
      <h2 id="update-title">Update while the proxy is running?</h2>
      <p id="update-description">
        Ghosty stops the chat proxy before it restarts, so Riot chat will disconnect. Press Start again once Ghosty is back.
      </p>
      <div class="dialog-actions">
        <button class="btn" onclick={() => (updateConfirmOpen = false)}>Not now</button>
        <button class="btn primary" onclick={() => void installUpdate()}>Stop proxy and update</button>
      </div>
    </div>
  </div>
{/if}

<div class="app">
  <nav class="sidebar" aria-label="Sections">
    {#each tabs as tab}
      <a href={tab.href} class:active={activeTab === tab.id} aria-current={activeTab === tab.id ? "page" : undefined}>{tab.label}</a>
    {/each}

    <div class="buddy" title={moodCaption().title}>
      <Ghost mood={snapshot.running ? snapshot.status : "nap"} />
      <strong>{moodCaption().title}</strong>
      <span>{moodCaption().line}</span>
    </div>
  </nav>

  <main class="content">
    {#if !updateDismissed && (updatePhase === "downloading" || updatePhase === "ready" || updatePhase === "installing" || updatePhase === "error")}
      <section class="update-card" data-phase={updatePhase} aria-live="polite">
        <div class="update-main">
          <Ghost mood={updatePhase === "error" ? "offline" : updatePhase === "ready" ? "chat" : "nap"} size={40} />
          <div class="update-body">
            {#if updatePhase === "downloading"}
              <strong>Getting Ghosty {updateVersion} ready…</strong>
              <span>
                {#if updatePercent() !== null}
                  {formatMegabytes(updateDownloaded)} of {formatMegabytes(updateTotal)}
                {:else}
                  {formatMegabytes(updateDownloaded)} so far
                {/if}
              </span>
              <div
                class="update-bar"
                role="progressbar"
                aria-label="Download progress"
                aria-valuemin="0"
                aria-valuemax="100"
                aria-valuenow={updatePercent() ?? undefined}
                data-indeterminate={updatePercent() === null}
              >
                <div style:width={`${updatePercent() ?? 30}%`}></div>
              </div>
            {:else if updatePhase === "ready"}
              <strong>Ghosty {updateVersion} is ready ✨</strong>
              <span>Restart to finish updating. It only takes a few seconds.</span>
            {:else if updatePhase === "installing"}
              <strong>Installing Ghosty {updateVersion}…</strong>
              <span>Ghosty will close and open again by itself.</span>
            {:else}
              <strong>The update didn't go through</strong>
              <span class="update-error">{updateError}</span>
            {/if}
          </div>
          <div class="update-actions">
            {#if updatePhase === "ready"}
              <button class="btn quiet" onclick={() => (updateDismissed = true)}>Later</button>
              <button class="btn primary" onclick={requestUpdateInstall}>Restart now</button>
            {:else if updatePhase === "error"}
              <button class="btn quiet" onclick={() => (updateDismissed = true)}>Dismiss</button>
              <button class="btn" onclick={retryUpdate}>Try again</button>
            {:else if updatePhase === "installing"}
              <Spinner />
            {/if}
          </div>
        </div>
        {#if updateNotes.length && (updatePhase === "downloading" || updatePhase === "ready")}
          <div class="update-notes">
            <div class="update-notes-head">
              <span>What's new</span>
              <button class="link" onclick={openReleasePage}>Full notes</button>
            </div>
            <ul>
              {#each updateNotes as note}
                <li>{note}</li>
              {/each}
            </ul>
          </div>
        {/if}
      </section>
    {/if}

    {#if error || refreshError}
      <div class="message error">{error || refreshError}</div>
    {/if}
    {#if notice}
      <div class="message">{notice}</div>
    {/if}

    {#if activeTab === "launch"}
      <section class="page">
        <h1>Launch</h1>
        <p class="lede">Ghosty starts a local chat proxy, then opens Riot Client through it so your status can be rewritten.</p>

        <h3>Game</h3>
        <div class="choice-list" role="radiogroup" aria-label="Game">
          {#each games as game}
            <button
              class="choice"
              role="radio"
              aria-checked={selectedGame === game.id}
              class:selected={selectedGame === game.id}
              onclick={() => selectGame(game.id)}
            >
              <span class="radio"></span>
              <span>{game.label}</span>
              <code>{game.hint}</code>
            </button>
          {/each}
        </div>

        <label class="row">
          <span class="row-text">
            <span>Open Riot Client after starting</span>
            <small>Turn off if you'd rather start the client yourself.</small>
          </span>
          <input class="toggle" type="checkbox" checked={launchGame} onchange={(event) => updateLaunchGame(event.currentTarget.checked)} />
        </label>

        <div class="actions">
          {#if snapshot.running}
            <button class="btn danger" disabled={busy} onclick={() => runAction(stop)}>Stop</button>
          {:else}
            <button class="btn primary" disabled={busy} onclick={() => runAction(start)}>
              {#if busy}<Spinner />{/if} Start
            </button>
          {/if}
          <button class="btn" disabled={busy} onclick={() => runAction(cleanRestart)} title="Close Riot, restart the proxy and launch the selected game">Clean restart</button>
          <span class="spacer"></span>
          <button class="btn quiet" disabled={busy} onclick={() => runAction(locate)}>Find Riot Client</button>
          <button class="btn quiet" disabled={busy} onclick={() => runAction(killRiot)}>Close Riot processes</button>
        </div>

        <p class="footnote">
          Riot Client: <code>{snapshot.riotClientPath ?? "not located yet"}</code>
        </p>
      </section>
    {/if}

    {#if activeTab === "presence"}
      <section class="page">
        <h1>Presence</h1>
        <p class="lede">Pick what your friends see. Changes apply right away while the proxy is running.</p>

        <h3>Show me as</h3>
        <div class="segmented" role="radiogroup" aria-label="Presence">
          {#each statuses as status}
            <button role="radio" aria-checked={snapshot.status === status.id} class:active={snapshot.status === status.id} disabled={busy} onclick={() => runAction(() => setStatus(status.id))}>
              {status.label}
            </button>
          {/each}
        </div>

        <h3>On startup</h3>
        <div class="segmented" role="radiogroup" aria-label="Startup status">
          {#each startupStatuses as startup}
            <button role="radio" aria-checked={snapshot.startupStatus === startup.id} class:active={snapshot.startupStatus === startup.id} disabled={busy} onclick={() => runAction(() => setStartupStatus(startup.id))}>
              {startup.id === "last" ? "Last used" : startup.label}
            </button>
          {/each}
        </div>

        <h3>Options</h3>
        <div class="rows">
          <label class="row">
            <span class="row-text">
              <span>Mask outgoing presence</span>
              <small>Send the status above instead of your real one.</small>
            </span>
            <input class="toggle" checked={snapshot.enabled} disabled={busy} type="checkbox" onchange={(event) => toggleChecked(event.currentTarget, snapshot.enabled, setEnabled)} />
          </label>
          <label class="row">
            <span class="row-text">
              <span>Lobby and champ select chat</span>
              <small>Keep talking to your party while hidden from everyone else.</small>
            </span>
            <input class="toggle" checked={snapshot.connectToMuc} disabled={busy} type="checkbox" onchange={(event) => toggleChecked(event.currentTarget, snapshot.connectToMuc, setConnectToMuc)} />
          </label>
          <label class="row">
            <span class="row-text">
              <span>Helper friend</span>
              <small>Adds a Ghosty contact you can message <code>online</code>, <code>offline</code>, <code>status</code> and so on.</small>
            </span>
            <input class="toggle" checked={snapshot.helperFriend} disabled={busy} type="checkbox" onchange={(event) => toggleChecked(event.currentTarget, snapshot.helperFriend, setHelperFriend)} />
          </label>
          <label class="row">
            <span class="row-text">
              <span>Safe mode</span>
              <small>Pass chat through untouched. Use it if chat stops working.</small>
            </span>
            <input class="toggle" checked={snapshot.safeMode} disabled={busy} type="checkbox" onchange={(event) => toggleChecked(event.currentTarget, snapshot.safeMode, setSafeMode)} />
          </label>
        </div>

        <p class="footnote">
          Shortcuts: <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>O</kbd> offline,
          <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>M</kbd> mobile,
          <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>N</kbd> online. The tray icon has the same options.
        </p>
      </section>
    {/if}

    {#if activeTab === "utility"}
      <section class="page">
        <h1>Utility</h1>
        <p class="lede">Little helpers that save you a click.</p>

        <div class="rows">
          <label class="row">
            <span class="row-text">
              <span>Auto accept matches</span>
              <small>{snapshot.autoAcceptState}</small>
            </span>
            <input class="toggle" checked={snapshot.autoAccept} disabled={busy} type="checkbox" onchange={(event) => toggleChecked(event.currentTarget, snapshot.autoAccept, setAutoAccept)} />
          </label>
          <div class="row">
            <span class="row-text">
              <span>Accept delay</span>
              <small>Wait this long before accepting, in case you want to decline.</small>
            </span>
            <div class="delay">
              <input
                aria-label="Auto accept delay"
                disabled={busy}
                max="10000"
                min="0"
                step="250"
                type="range"
                value={snapshot.autoAcceptDelayMs}
                onchange={(event) => runAction(() => setAutoAcceptDelayMs(parseDelayInput(event.currentTarget.value)))}
              />
              <output>{autoAcceptDelayLabel(snapshot.autoAcceptDelayMs)}</output>
            </div>
          </div>
        </div>

        <h3>Discord webhook</h3>
        <label class="field">
          <span class="sr-only">Discord webhook URL</span>
          <input
            class="input"
            disabled={busy}
            placeholder="https://discord.com/api/webhooks/…"
            type="url"
            value={snapshot.discordWebhookUrl}
            onchange={(event) => runAction(() => setDiscordWebhookUrl(event.currentTarget.value))}
          />
        </label>
      </section>
    {/if}

    {#if activeTab === "debug"}
      <section class="page wide">
        <h1>Debug</h1>

        <div class="columns">
          <div>
            <h3>Connection</h3>
            <ul class="health">
              {#each healthSteps(snapshot.health) as step}
                <li data-state={step.state}>
                  <span class="label">{step.label}</span>
                  <span class="detail">{step.detail}</span>
                </li>
              {/each}
            </ul>
            <p class="footnote">
              {snapshot.health.activeConnections} active connection{snapshot.health.activeConnections === 1 ? "" : "s"},
              {snapshot.health.reconnectAttempts} reconnect{snapshot.health.reconnectAttempts === 1 ? "" : "s"}
            </p>
          </div>

          <div>
            <h3>Proxy</h3>
            <dl class="kv">
              <dt>Config</dt>
              <dd>{snapshot.configPort ? `http://127.0.0.1:${snapshot.configPort}` : "not running"}</dd>
              <dt>Local chat</dt>
              <dd>{snapshot.chatPort ? `127.0.0.1:${snapshot.chatPort}` : "not running"}</dd>
              <dt>Riot chat</dt>
              <dd>{snapshot.riotChatHost ? `${snapshot.riotChatHost}:${snapshot.riotChatPort}` : "waiting for client config"}</dd>
              <dt>Riot Client</dt>
              <dd>{snapshot.riotClientPath ?? "not found"}</dd>
            </dl>

            <h3 class="with-action">
              Preflight
              <button class="link" disabled={busy} onclick={() => runAction(runPreflight)}>Run checks</button>
            </h3>
            {#if preflightReport}
              <ul class="health">
                {#each preflightReport.checks as check}
                  <li data-state={check.ok ? "active" : "error"}>
                    <span class="label">{check.label}</span>
                    <span class="detail">{check.detail}</span>
                  </li>
                {/each}
              </ul>
            {:else}
              <p class="footnote">Not run yet. Press Run checks.</p>
            {/if}
          </div>
        </div>

        <h3>League Client API</h3>
        <div class="request">
          <select class="input method" value={lcuMethod} onchange={(event) => (lcuMethod = event.currentTarget.value)} aria-label="Method">
            {#each lcuMethods as method}
              <option value={method}>{method}</option>
            {/each}
          </select>
          <input class="input mono" value={lcuEndpoint} oninput={(event) => (lcuEndpoint = event.currentTarget.value)} placeholder="/lol-summoner/v1/current-summoner" aria-label="Path" />
          <select class="input preset" value="" onchange={(event) => { lcuEndpoint = event.currentTarget.value; event.currentTarget.value = ""; }} aria-label="Common endpoints">
            <option value="" disabled>Presets</option>
            {#each lcuEndpoints as endpoint}
              <option value={endpoint.path}>{endpoint.label}</option>
            {/each}
          </select>
          <button class="btn primary" disabled={busy} onclick={() => runAction(callLcuApi)}>Send</button>
        </div>
        {#if lcuMethod !== "GET" && lcuMethod !== "DELETE"}
          <textarea class="input mono body" value={lcuBody} oninput={(event) => (lcuBody = event.currentTarget.value)} placeholder={`{ "key": "value" }`} aria-label="JSON body"></textarea>
        {/if}
        {#if lcuResponse}
          <div class="response">
            <div class="response-meta">
              <span class="code" class:ok={lcuResponse.ok}>{lcuResponse.status}</span>
              {lcuResponse.method} {lcuResponse.endpoint}
            </div>
            <pre>{lcuResponseText()}</pre>
          </div>
        {/if}

        <h3 class="with-action">
          Log
          <span class="filters">
            {#each ["all", "config", "chat", "launch", "error", "system"] as filter}
              <button class:active={logFilter === filter} onclick={() => (logFilter = filter as "all" | LogCategory)}>{filter}</button>
            {/each}
          </span>
          <button class="link" disabled={busy} onclick={() => runAction(copyLogs)}>Copy</button>
        </h3>
        <ScrollArea class="console">
          {#if filteredLogs().length}
            {#each filteredLogs() as line}
              <p data-level={line.level}>
                <span class="ts">{line.timestamp}</span>
                <span class="cat">{line.category}</span>
                {line.message}
              </p>
            {/each}
          {:else}
            <p class="empty">All quiet. Nothing logged yet.</p>
          {/if}
        </ScrollArea>

        <h3 class="with-action">
          XMPP stream
          <label class="inline-check">
            <input type="checkbox" checked={streamAutoScroll} onchange={toggleStreamAutoScroll} />
            Follow
          </label>
          <button class="link" disabled={busy} onclick={() => runAction(copyStreamEvents)}>Copy</button>
        </h3>
        <ScrollArea class="console" bind:viewportRef={streamLogElement}>
          {#if streamEvents().length}
            {#each streamEvents() as event}
              <p>
                <span class="ts">{event.timestamp}</span>
                <span class="cat">{event.direction}</span>
                <span class="ts">{event.bytes}b</span>
                {event.preview}
              </p>
            {/each}
          {:else}
            <p class="empty">No chat traffic yet. Start the proxy and it shows up here.</p>
          {/if}
        </ScrollArea>
      </section>
    {/if}
  </main>
</div>
