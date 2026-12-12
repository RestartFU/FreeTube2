<template>
  <svg
    class="ftOutlineIcon"
    viewBox="0 0 24 24"
    aria-hidden="true"
    focusable="false"
  >
    <path
      v-for="(d, index) in ICONS[name]"
      :key="index"
      :d="d"
    />
  </svg>
</template>

<script setup>
defineProps({
  name: {
    type: String,
    required: true
  }
})

const ICONS = {
  menu: ['M4 6h16M4 12h16M4 18h16'],
  search: ['M11 4a7 7 0 1 0 0 14 7 7 0 0 0 0-14z', 'm20 20-4.2-4.2'],
  subscriptions: ['M5.5 8h13A2.5 2.5 0 0 1 21 10.5v8a2.5 2.5 0 0 1-2.5 2.5h-13A2.5 2.5 0 0 1 3 18.5v-8A2.5 2.5 0 0 1 5.5 8z', 'M6 5h12M8 2.5h8', 'm10.5 11.5 4 2.5-4 2.5z'],
  channels: ['M9 4.5a3.5 3.5 0 1 0 0 7 3.5 3.5 0 0 0 0-7z', 'M2.5 20c.5-3.5 3.2-5.5 6.5-5.5s6 2 6.5 5.5', 'M16 4.7a3.5 3.5 0 0 1 0 6.6M18 14.8c2 .7 3.2 2.5 3.5 5.2'],
  trending: ['M12 2.5c.6 3.6 5.5 5.6 5.5 11a5.5 5.5 0 0 1-11 0c0-2.3 1-3.8 2.4-5 .2 2 1.2 3.2 2.4 3.6-.6-3.5.3-6.8.7-9.6z'],
  popular: ['m3 17 6-6 4 4 8-8', 'M15 7h6v6'],
  playlists: ['M4 6h12M4 11h12M4 16h7', 'M15 14v7l5.5-3.5z'],
  history: ['M3.5 12a8.5 8.5 0 1 0 2.5-6', 'M3.5 4v4h4M12 7.5V12l3 2'],
  settings: ['M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.22.38a2 2 0 0 0 .73 2.73l.15.1a2 2 0 0 1 1 1.72v.51a2 2 0 0 1-1 1.74l-.15.09a2 2 0 0 0-.73 2.73l.22.38a2 2 0 0 0 2.73.73l.15-.08a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.08a2 2 0 0 0 2.73-.73l.22-.39a2 2 0 0 0-.73-2.73l-.15-.08a2 2 0 0 1-1-1.74v-.5a2 2 0 0 1 1-1.74l.15-.09a2 2 0 0 0 .73-2.73l-.22-.38a2 2 0 0 0-2.73-.73l-.15.08a2 2 0 0 1-2 0l-.43-.25a2 2 0 0 1-1-1.73V4a2 2 0 0 0-2-2z', 'M12 9a3 3 0 1 0 0 6 3 3 0 0 0 0-6z'],
  about: ['M12 3a9 9 0 1 0 0 18 9 9 0 0 0 0-18z', 'M12 11v5.5M12 7.6v.1'],
  newWindow: ['M8.5 3.5h10a2 2 0 0 1 2 2v10', 'M5.5 7.5h10a2 2 0 0 1 2 2v9a2 2 0 0 1-2 2h-10a2 2 0 0 1-2-2v-9a2 2 0 0 1 2-2z'],
  filter: ['M4 6h16M7 12h10M10 18h4'],
  minimize: ['M5 12h14'],
  maximize: ['M7 5h10a2 2 0 0 1 2 2v10a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V7a2 2 0 0 1 2-2z'],
  restore: ['M6 9h7a2 2 0 0 1 2 2v7a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2v-7a2 2 0 0 1 2-2z', 'M9 5.5V5a1 1 0 0 1 1-1h8a2 2 0 0 1 2 2v8a1 1 0 0 1-1 1h-.5'],
  close: ['m6 6 12 12M18 6 6 18'],
}
</script>

<style scoped>
.ftOutlineIcon {
  display: block;
  inline-size: 24px;
  block-size: 24px;
  flex: none;
  fill: none;
  stroke: currentcolor;
  stroke-width: 1.75;
  stroke-linecap: round;
  stroke-linejoin: round;
}
</style>
