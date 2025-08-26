<template>
  <section>
      <h2 class="flex justify-center text-xl font-bold mb-4">Sample Table</h2>
      <Table :data="data" :columns="columns" />
  </section>
</template>

<script setup lang="ts">
import { data, columns } from '~/data/users'
</script>
