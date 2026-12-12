<template>
  <div
    class="windowControls"
    :class="{ colored: barColor }"
    role="group"
    :aria-label="t('Window')"
  >
    <button
      class="windowButton"
      :aria-label="t('Minimize')"
      :title="t('Minimize')"
      @click="minimize"
    >
      <FtOutlineIcon name="minimize" />
    </button>
    <button
      class="windowButton"
      :aria-label="maximizeLabel"
      :title="maximizeLabel"
      @click="toggleMaximize"
    >
      <FtOutlineIcon :name="isExpanded ? 'restore' : 'maximize'" />
    </button>
    <button
      class="windowButton close"
      :aria-label="t('Close')"
      :title="t('Close')"
      @click="close"
    >
      <FtOutlineIcon name="close" />
    </button>
  </div>
</template>

<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import { useI18n } from 'vue-i18n'

import FtOutlineIcon from '../FtOutlineIcon/FtOutlineIcon.vue'

import store from '../../store/index'

const { t } = useI18n()

/** @type {import('vue').ComputedRef<boolean>} */
const barColor = computed(() => store.getters.getBarColor)

const isExpanded = ref(false)

const maximizeLabel = computed(() => isExpanded.value ? t('Restore') : t('Maximize'))

function minimize() {
  window.ftElectron.minimizeWindow()
}

function toggleMaximize() {
  window.ftElectron.toggleMaximizeWindow()
}

function close() {
  window.ftElectron.closeWindow()
}

onMounted(() => {
  window.ftElectron.handleWindowExpandedChange((expanded) => {
    isExpanded.value = expanded
  })
})

onBeforeUnmount(() => {
  window.ftElectron.handleWindowExpandedChange(null)
})
</script>

<style scoped src="./WindowControls.css" />
