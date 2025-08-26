<template>
  <div class="flex justify-center">
    <div class="w-fit p-6 bg-white rounded shadow">
      <h1 class="text-2xl font-bold mb-4">User Details</h1>
      <div class="mb-2"><span class="font-semibold">Name:</span> {{ name }}</div>
      <div class="mb-2"><span class="font-semibold">Age:</span> {{ age }}</div>
      <div class="mb-2"><span class="font-semibold">Department:</span> {{ department }}</div>
      <NuxtLink to="/" class="text-blue-600 hover:underline mt-4 inline-block">Back to Home</NuxtLink>
    </div>
  </div>
</template>

<script setup lang="ts">
const route = useRoute()
const name = route.query.name as string || ''
const age = route.query.age as string || ''
const department = route.query.department as string || ''
</script>
