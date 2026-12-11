<template>
  <svg
    class="ftLogoMark"
    viewBox="0 0 24 24"
    aria-hidden="true"
    focusable="false"
  >
    <g class="bars">
      <rect
        width="5.6"
        height="20"
        x="2"
        y="2"
        rx="2.3"
      />
      <rect
        width="12.6"
        height="5.6"
        x="9.4"
        y="2"
        rx="2.3"
      />
    </g>
    <path
      class="play"
      d="M9.6 11v8.8c0 1 1.1 1.6 1.9 1l6.6-4.4c.7-.5.7-1.5 0-2L11.5 10c-.8-.6-1.9 0-1.9 1z"
    />
  </svg>
</template>

<style scoped>
.ftLogoMark {
  display: block;
  inline-size: 1em;
  block-size: 1em;
}

.bars {
  fill: var(--logo-mark-bars);
}

.play {
  fill: var(--logo-mark-play);
}
</style>
