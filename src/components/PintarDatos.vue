<template>
  <q-table
    class="q-mt-md"
    title="Productos"
    no-data-label="Sin productos para mostrar"
    :rows="productos"
    :columns="columns"
    row-key="name"
  >
  </q-table>
</template>

<script>
const columns = [
  {
    name: 'producto',
    label: 'Producto',
    field: 'producto',
    sortable: true,
    align: 'left',
  },
  {
    name: 'prioridad',
    label: 'Prioridad',
    field: 'prioridad',
    sortable: true,
    align: 'left',
  },
]

const rows = [
  {
    producto: 'producto 1',
    prioridad: 'Máxima',
  },
]

export default {
  props: {
    productos: Array,
  },

  setup() {
    return {
      columns,
      rows,
    }
  },
}
</script>
