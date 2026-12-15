<script lang="ts">
  // nap: proxy stopped. offline: running but invisible to friends.
  type Mood = "nap" | "chat" | "mobile" | "offline";

  let { mood = "offline", size = 56 } = $props<{ mood?: Mood; size?: number }>();
</script>

<svg
  class="ghost"
  data-mood={mood}
  width={size}
  height={size * 1.1}
  viewBox="0 0 64 70"
  aria-hidden="true"
>
  <g class="float">
    <path
      class="body"
      d="M10 32a22 22 0 0 1 44 0v30l-7.3-5.5-7.4 5.5-7.3-5.5-7.3 5.5-7.4-5.5L10 62Z"
    />
    <ellipse class="blush" cx="19.5" cy="40" rx="3.6" ry="2.2" />
    <ellipse class="blush" cx="44.5" cy="40" rx="3.6" ry="2.2" />

    {#if mood === "nap"}
      <path class="sleepy" d="M21 34q3.5 3 7 0M36 34q3.5 3 7 0" />
      <path class="mouth" d="M30 42.5q2 1.2 4 0" />
      <text class="zz" x="50" y="14">z</text>
      <text class="zz small" x="57" y="7">z</text>
    {:else if mood === "offline"}
      <g class="eyes">
        <circle cx="24.5" cy="33" r="3.2" />
        <circle cx="39.5" cy="33" r="3.2" />
      </g>
      <circle class="hush" cx="32" cy="42" r="1.9" />
    {:else}
      <g class="eyes">
        <!-- on mobile the ghost glances down at its phone -->
        <circle cx={mood === "mobile" ? 26 : 24.5} cy={mood === "mobile" ? 34.5 : 33} r="3.2" />
        <circle cx={mood === "mobile" ? 41 : 39.5} cy={mood === "mobile" ? 34.5 : 33} r="3.2" />
      </g>
      <path class="mouth" d="M28.5 41q3.5 3.5 7 0" />
    {/if}

    {#if mood === "mobile"}
      <g class="phone">
        <rect x="45" y="44" width="10" height="16" rx="2.2" />
        <rect class="screen" x="47" y="46.5" width="6" height="9" rx="0.8" />
      </g>
    {/if}
  </g>
</svg>

<style>
  .ghost {
    display: block;
    overflow: visible;
  }

  .body {
    fill: var(--g-ghost, #f3ede6);
    transition: opacity 300ms ease;
  }

  .blush {
    fill: var(--g-accent, #f4b6c2);
    opacity: 0.7;
  }

  .eyes circle {
    fill: var(--g-ghost-ink, #2a2326);
  }

  .sleepy,
  .mouth {
    fill: none;
    stroke: var(--g-ghost-ink, #2a2326);
    stroke-width: 2;
    stroke-linecap: round;
  }

  .zz {
    fill: var(--g-muted, #9c96aa);
    font-family: inherit;
    font-size: 10px;
    font-weight: 700;
  }

  .zz.small {
    font-size: 7px;
  }

  .phone rect {
    fill: var(--g-ghost-ink, #2a2326);
  }

  .phone .screen {
    fill: var(--g-info, #a9c8f0);
  }

  .hush {
    fill: var(--g-ghost-ink, #2a2326);
  }

  /* invisible: see-through, with a dashed outline so it's still findable */
  [data-mood="offline"] .body {
    fill-opacity: 0.22;
    stroke: var(--g-ghost, #f3ede6);
    stroke-width: 1.5;
    stroke-dasharray: 3 3;
  }

  [data-mood="offline"] .eyes circle,
  [data-mood="offline"] .hush {
    fill: var(--g-ghost, #f3ede6);
  }

  [data-mood="offline"] .blush {
    opacity: 0.35;
  }

  @media (prefers-reduced-motion: no-preference) {
    .float {
      animation: bob 3.2s ease-in-out infinite;
    }

    .eyes {
      transform-box: fill-box;
      transform-origin: center;
      animation: blink 4.5s infinite;
    }

    .zz {
      animation: drift 2.6s ease-in-out infinite;
    }

    .zz.small {
      animation-delay: 0.6s;
    }
  }

  @keyframes bob {
    0%,
    100% {
      transform: translateY(0);
    }
    50% {
      transform: translateY(-3px);
    }
  }

  @keyframes blink {
    0%,
    94%,
    100% {
      transform: scaleY(1);
    }
    97% {
      transform: scaleY(0.1);
    }
  }

  @keyframes drift {
    0%,
    100% {
      opacity: 0.3;
      transform: translateY(0);
    }
    50% {
      opacity: 1;
      transform: translateY(-2px);
    }
  }
</style>
