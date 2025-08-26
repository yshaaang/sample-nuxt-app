<template>
  <div class="flex flex-col gap-y-4">
    <div class="flex flex-wrap gap-2 mb-2">
      <FilterButton
        v-for="dept in uniqueDepartments"
        :key="dept"
        :selected="selectedDepartments.includes(dept)"
        @toggle="toggleDepartment(dept)"
      >
        {{ dept }}
      </FilterButton>
    </div>
    <div ref="container" class="overflow-y-auto border min-h-0" :style="{ height: lockedHeight ?? 'auto' }">
      <table class="min-w-full">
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
            v-for="(row, index) in paginatedData"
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
    </div>
    <div class="flex items-center justify-between mb-2">
      <div>
        <label for="rowsPerPage" class="mr-2">Rows per page:</label>
        <select id="rowsPerPage" v-model.number="rowsPerPage" class="border rounded px-2 py-1 cursor-pointer hover:bg-gray-100">
          <option v-for="option in rowsPerPageOptions" :key="option" :value="option">{{ option }}</option>
        </select>
      </div>
      <div>
        <Button
          class="mr-1"
          :disabled="currentPage === 1"
          @click="currentPage--"
        >Prev</Button>
        <span>Page {{ currentPage }} of {{ totalPages }}</span>
        <Button
          class="ml-1"
          :disabled="currentPage === totalPages"
          @click="currentPage++"
        >Next</Button>
      </div>
    </div>
  </div>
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

// Container height
const container = ref<HTMLDivElement | null>(null)
const lockedHeight = ref<string | null>(null)

function sortBy(key: keyof Row) {
  if (sortKey.value === key) {
    sortOrder.value = sortOrder.value === 'asc' ? 'desc' : 'asc'
  } else {
    sortKey.value = key
    sortOrder.value = 'asc'
  }
}

// Department filter state
const uniqueDepartments = computed<string[]>(() => {
  const set = new Set(props.data.map(row => row.department))
  return Array.from(set)
})
const selectedDepartments = ref<string[]>([])

function toggleDepartment(dept: string) {
  if (selectedDepartments.value.includes(dept)) {
    selectedDepartments.value = selectedDepartments.value.filter(d => d !== dept)
  } else {
    selectedDepartments.value.push(dept)
  }
}

const filteredData = computed<Row[]>(() => {
  if (selectedDepartments.value.length === 0) return props.data
  return props.data.filter(row => selectedDepartments.value.includes(row.department))
})

const sortedData = computed<Row[]>(() => {
  return [...filteredData.value].sort((a, b) => {
    const valA = a[sortKey.value]
    const valB = b[sortKey.value]
    if (valA < valB) return sortOrder.value === 'asc' ? -1 : 1
    if (valA > valB) return sortOrder.value === 'asc' ? 1 : -1
    return 0
  })
})

// Pagination state
const rowsPerPageOptions = [10, 20, 50]
const rowsPerPage = ref<number>(10)
const currentPage = ref<number>(1)

const totalPages = computed(() => {
  return Math.max(1, Math.ceil(sortedData.value.length / rowsPerPage.value))
})

const paginatedData = computed<Row[]>(() => {
  const start = (currentPage.value - 1) * rowsPerPage.value
  return sortedData.value.slice(start, start + rowsPerPage.value)
})

watch([rowsPerPage, sortedData], () => {
  currentPage.value = 1
})

watch(currentPage, (val) => {
  if (val > totalPages.value) currentPage.value = totalPages.value
  if (val < 1) currentPage.value = 1
})

const router = useRouter()
function handleRowClick(row: Row) {
  router.push({
    path: '/user',
    query: { name: row.name, age: String(row.age), department: row.department }
  })
}

onMounted(async () => {
  await nextTick()
  if (container.value) {
    lockedHeight.value = container.value.offsetHeight + 'px'
  }
})
</script>
