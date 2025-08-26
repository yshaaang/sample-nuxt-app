<template>
  <button
    :class="[
      'px-2 py-1 border rounded cursor-pointer',
      disabled
        ? 'bg-gray-200 text-gray-400 cursor-not-allowed'
        : 'hover:bg-blue-100'
    ]"
    :disabled="disabled"
  >
    <slot />
  </button>
</template>

<script setup lang="ts">
const props = defineProps<{
  disabled?: boolean
}>()
</script>
