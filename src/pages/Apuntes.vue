<template>
  <q-page padding>
    <h4>Lista de Apuntes</h4>

    <pre>{{ producto }} - {{ seleccion }}</pre>

    <q-form
      class="row q-col-gutter-md"
      @submit.prevent="procesarFormulario"
      @reset="resetFormulario"
      ref="myForm"
    >
      <div class="col-12 col-sm-6">
        <q-input
          label="Producto"
          v-model="producto"
          hint="¿Cómo se llama el producto? Ej: Harina"
          lazy-rules
          :rules="[(val) => (val && val.length > 0) || 'Por favor, escribe algo']"
        >
        </q-input>
      </div>

      <div class="col-12 col-sm-6">
        <q-select
          label="Prioridad"
          v-model="seleccion"
          :options="opciones"
          hint="Dime su prioridad. Ej: Urgente"
          lazy-rules
          :rules="[(val) => (val && val.length > 0) || 'Por favor, escribe algo']"
        >
        </q-select>
      </div>

      <div class="col-12">
        <q-btn label="Aceptar" color="primary" type="submit"> </q-btn>
        <q-btn label="Reset" color="primary" outline class="q-ml-sm" type="reset"></q-btn>
      </div>
    </q-form>

    <pintar-datos :productos="productos"></pintar-datos>
  </q-page>
</template>

<script>
import { ref } from 'vue'
import { useQuasar } from 'quasar'
import PintarDatos from 'src/components/PintarDatos.vue'
export default {
  components: { PintarDatos },
  setup() {
    const $q = useQuasar()
    const myForm = ref(null)
    const producto = ref(null)
    const seleccion = ref(null)
    const opciones = ['Alta', 'Media', 'Baja']
    const productos = ref([])

    const procesarFormulario = () => {
      console.log('se envia el formulario')
      $q.notify({
        color: 'positive',
        textColor: 'white',
        icon: 'cloud_done',
        message: 'Producto añadido',
      })

      //Procesar el formulario
      productos.value = [
        ...productos.value,
        {
          producto: producto.value,
          prioridad: seleccion.value,
        },
      ]

      // Limpiar los campos de entrada
      myForm.value.resetValidation()
      resetFormulario()
    }

    const resetFormulario = () => {
      console.log('se resetea el formulario')
      producto.value = null
      seleccion.value = null
    }

    return {
      producto,
      seleccion,
      opciones,
      procesarFormulario,
      resetFormulario,
      myForm,
      productos,
    }
  },
}
</script>
