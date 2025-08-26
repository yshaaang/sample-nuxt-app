<template>
  <table class="min-w-full border">
    <thead class="bg-gray-100">
      <tr>
        <th
          v-for="col in columns"
          :key="col.key"
          class="px-4 py-2 border cursor-pointer hover:bg-gray-300"
          @click="sortBy(col.key)"
        >
          {{ col.label }}
          <span v-if="sortKey === col.key">
            {{ sortOrder === 'asc' ? '▲' : '▼' }}
          </span>
        </th>
      </tr>
    </thead>
    <tbody>
      <tr
        v-for="(row, index) in sortedData"
        :key="index"
        class="hover:bg-blue-100 cursor-pointer transition-colors"
        @click="handleRowClick(row)"
      >
        <td class="px-4 py-2 border">{{ row.name }}</td>
        <td class="px-4 py-2 border">{{ row.age }}</td>
        <td class="px-4 py-2 border">{{ row.department }}</td>
      </tr>
    </tbody>
  </table>
</template>

<script setup lang="ts">
// Row type
interface Row {
  name: string
  age: number
  department: string
}

// Column type
interface Column {
  key: keyof Row
  label: string
}

const props = defineProps<{
  data: Row[]
  columns: Column[]
}>()

// Sorting state
const sortKey = ref<keyof Row>(props.columns[0]?.key ?? 'name')
const sortOrder = ref<'asc' | 'desc'>('asc')

function sortBy(key: keyof Row) {
  if (sortKey.value === key) {
    sortOrder.value = sortOrder.value === 'asc' ? 'desc' : 'asc'
  } else {
    sortKey.value = key
    sortOrder.value = 'asc'
  }
}

const sortedData = computed<Row[]>(() => {
  return [...props.data].sort((a, b) => {
    const valA = a[sortKey.value]
    const valB = b[sortKey.value]
    if (valA < valB) return sortOrder.value === 'asc' ? -1 : 1
    if (valA > valB) return sortOrder.value === 'asc' ? 1 : -1
    return 0
  })
})

const router = useRouter()
function handleRowClick(row: Row) {
  router.push({
    path: '/user',
    query: { name: row.name, age: String(row.age), department: row.department }
  })
}
</script>
