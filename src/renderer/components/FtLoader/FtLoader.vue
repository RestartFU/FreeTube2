<template>
  <div
    class="container"
    :class="{ fullscreen }"
  >
    <div class="spinner" />
  </div>
</template>

<script setup>
defineProps({
  fullscreen: {
    type: Boolean,
    default: false
  }
})
</script>

<style scoped src="./FtLoader.css" />
