<template>
  <div class="editable-table-container">
    <n-card title="Редактируемая таблица цен" size="small">
      <n-data-table
        :columns="columns"
        :data="tableData"
        :pagination="pagination"
        :row-key="(row) => row.id"
        bordered
      />
    </n-card>
  </div>
</template>

<script setup lang="ts">
import { ref, h} from 'vue'
import {
  NDataTable,
  NSwitch,
  NDatePicker,
  NInputNumber,
  NCard,
  type DataTableColumns,
} from 'naive-ui'

interface TableRow {
  id: number
  steName: string
  isActual: boolean
  priceEndDate: number | null
  priceNotNds: number
  nds: number
  price: number
  fillEndDate: number
}

const initialData: TableRow[] = [
  {
    id: 1,
    steName: 'СТЕ-001 Основная',
    isActual: true,
    priceEndDate: new Date('2024-12-31').getTime(),
    priceNotNds: 1000,
    nds: 20,
    price: 1200,
    fillEndDate: new Date('2024-11-30').getTime()
  },
  {
    id: 2,
    steName: 'СТЕ-002 Дополнительная',
    isActual: false,
    priceEndDate: new Date('2024-10-31').getTime(),
    priceNotNds: 2500,
    nds: 20,
    price: 3000,
    fillEndDate: new Date('2024-09-30').getTime()
  },
  {
    id: 3,
    steName: 'СТЕ-003 Резервная',
    isActual: true,
    priceEndDate: new Date('2024-11-30').getTime(),
    priceNotNds: 1800,
    nds: 10,
    price: 1980,
    fillEndDate: new Date('2024-10-31').getTime()
  },
  {
    id: 4,
    steName: 'СТЕ-004 Экспертная',
    isActual: true,
    priceEndDate: new Date('2025-01-31').getTime(),
    priceNotNds: 3200,
    nds: 20,
    price: 3840,
    fillEndDate: new Date('2024-12-31').getTime()
  },
  {
    id: 5,
    steName: 'СТЕ-005 Специальная',
    isActual: false,
    priceEndDate: new Date('2024-09-30').getTime(),
    priceNotNds: 1500,
    nds: 0,
    price: 1500,
    fillEndDate: new Date('2024-08-31').getTime()
  }
]

const tableData = ref<TableRow[]>(initialData)

const calculatePrice = (priceNotNds: number, nds: number): number => {
  return priceNotNds + (priceNotNds * nds / 100)
}

const logRowChanges = (row: TableRow) => {
  console.log('Изменение строки:', {
    id: row.id,
    isActual: row.isActual,
    price: row.price,
    priceNotNds: row.priceNotNds,
    nds: row.nds,
    priceEndDate: row.priceEndDate ? new Date(row.priceEndDate).toISOString().split('T')[0] : null
  })
}

const updateRowData = (rowId: number, updates: Partial<TableRow>) => {
  const rowIndex = tableData.value.findIndex(row => row.id === rowId)
  if (rowIndex !== -1) {
    const oldRow = { ...tableData.value[rowIndex] }
    
    if (updates.priceNotNds !== undefined || updates.nds !== undefined) {
      const newPriceNotNds = updates.priceNotNds ?? oldRow.priceNotNds
      const newNds = updates.nds ?? oldRow.nds
      updates.price = calculatePrice(newPriceNotNds, newNds)
    }
    
    tableData.value[rowIndex] = { ...oldRow, ...updates }
    logRowChanges(tableData.value[rowIndex])
  }
}

const columns: DataTableColumns<TableRow> = [
  {
    key: 'steName',
    title: 'Наименование СТЕ',
    sorter: (row1, row2) => row1.steName.localeCompare(row2.steName),
    minWidth: 200
  },
  {
    key: 'isActual',
    title: 'Актуальность',
    render(row) {
      return h(NSwitch, {
        value: row.isActual,
        onUpdateValue: (value: boolean) => {
          updateRowData(row.id, { isActual: value })
        },
        size: 'medium'
      })
    },
    width: 120
  },
  {
    key: 'priceEndDate',
    title: 'Срок действия предоставленных сведений',
    render(row) {
      return h(NDatePicker, {
        value: row.priceEndDate,
        onUpdateValue: (value: number | null) => {
          updateRowData(row.id, { priceEndDate: value })
        },
        type: 'date',
        clearable: true,
        style: { width: '180px' }
      })
    },
    width: 220
  },
  {
    key: 'priceNotNds',
    title: 'Цена, руб. без НДС',
    render(row) {
      return h(NInputNumber, {
        value: row.priceNotNds,
        onUpdateValue: (value: number | null) => {
          if (value !== null) {
            updateRowData(row.id, { priceNotNds: value })
          }
        },
        min: 0,
        step: 100,
        clearable: true,
        style: { width: '150px' }
      })
    },
    width: 170
  },
  {
    key: 'nds',
    title: 'НДС, %',
    render(row) {
      return h(NInputNumber, {
        value: row.nds,
        onUpdateValue: (value: number | null) => {
          if (value !== null) {
            updateRowData(row.id, { nds: value })
          }
        },
        min: 0,
        max: 100,
        step: 1,
        clearable: true,
        style: { width: '120px' }
      })
    },
    width: 130
  },
  {
    key: 'price',
    title: 'Цена, руб. с НДС',
    render(row) {
      return h('span', { style: { fontWeight: 'bold' } }, 
        row.price.toLocaleString('ru-RU', { minimumFractionDigits: 2 })
      )
    },
    sorter: (row1, row2) => row1.price - row2.price,
    width: 150
  },
  {
    key: 'fillEndDate',
    title: 'Срок заполнения',
    render(row) {
      return h('span', 
        new Date(row.fillEndDate).toLocaleDateString('ru-RU')
      )
    },
    width: 150
  }
]

const pagination = {
  pageSize: 10
}
</script>

<style scoped>

.editable-table-container {
  padding: 20px;
  max-width: 1200px;
  margin: 0 auto;
}

.n-card {
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

:deep(.n-data-table .n-data-table-th) {
  text-transform: uppercase;
  color: #fff;
  background-color: #5082E3;
  font-weight: 600;
}

:deep(.n-data-table .n-data-table-tr:hover) {
  background-color: #f8f9fa;
}
</style>