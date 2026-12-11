<template>
  <div
    class="relative watchVideoRecommendations"
  >
    <div class="VideoRecommendationsTopBar">
      <h3 class="upNextTitle">
        {{ $t("Up Next") }}
      </h3>
      <button
        v-if="showAutoplayToggle"
        type="button"
        role="switch"
        class="autoplayToggle"
        :aria-checked="autoplayEnabled"
        @click="toggleAutoplay"
      >
        {{ $t("Video.Autoplay") }}
        <span
          class="autoplayTrack"
          :class="{ on: autoplayEnabled }"
          aria-hidden="true"
        />
      </button>
    </div>
    <FtListVideoLazy
      v-for="video in data"
      :key="video.videoId"
      :data="video"
      appearance="recommendation"
      force-list-type="list"
      :use-channels-hidden-preference="true"
      @pause-player="pausePlayer"
    />
  </div>
</template>

<script setup>
import FtListVideoLazy from '../FtListVideoLazy.vue'

defineProps({
  data: {
    type: Array,
    required: true
  },
  showAutoplayToggle: {
    type: Boolean,
    default: false
  },
  autoplayEnabled: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['pause-player', 'toggle-autoplay'])

function pausePlayer() {
  emit('pause-player')
}

function toggleAutoplay() {
  emit('toggle-autoplay')
}
</script>

<style scoped src="./WatchVideoRecommendations.css" />
