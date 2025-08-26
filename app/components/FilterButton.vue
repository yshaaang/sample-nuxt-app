<template>
  <button
    :class="[
      'px-3 py-1 rounded border cursor-pointer',
      selected
        ? 'bg-blue-500 text-white hover:bg-blue-600'
        : 'hover:bg-blue-100'
    ]"
    @click="$emit('toggle')"
  >
    <slot />
  </button>
</template>

<script setup lang="ts">
const props = defineProps<{
  selected: boolean
}>()
</script>
