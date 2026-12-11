<template>
  <label
    class="pure-material-slider"
    :class="{ disabled }"
    :for="id"
    :data-settings-search-label="label"
    :style="{ '--slider-fill': fillPercentage + '%' }"
  >
    <span class="label">
      {{ $t('Display Label', {label: label, value: displayLabel}) }}
    </span>
    <input
      :id="id"
      v-model.number="currentValue"
      class="input"
      :disabled="disabled"
      type="range"
      :min="minValue"
      :max="maxValue"
      :step="step"
      @change="change"
    >
  </label>
</template>

<script setup>
import { computed, ref, useId, watch } from 'vue'

const props = defineProps({
  label: {
    type: String,
    required: true
  },
  defaultValue: {
    type: Number,
    required: true
  },
  minValue: {
    type: Number,
    required: true
  },
  maxValue: {
    type: Number,
    required: true
  },
  step: {
    type: Number,
    required: true
  },
  valueExtension: {
    type: String,
    default: null
  },
  disabled: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['change'])

const id = useId()
const currentValue = ref(props.defaultValue)

watch(() => props.defaultValue, (value) => {
  if (currentValue.value !== value) {
    currentValue.value = value
  }
})

const displayLabel = computed(() => {
  if (props.valueExtension === null) {
    return currentValue.value
  } else {
    return `${currentValue.value}${props.valueExtension}`
  }
})

const fillPercentage = computed(() => {
  const range = props.maxValue - props.minValue
  return range > 0 ? ((currentValue.value - props.minValue) / range) * 100 : 0
})

function change() {
  emit('change', currentValue.value)
}

</script>
<style scoped src="./FtSlider.css" />
