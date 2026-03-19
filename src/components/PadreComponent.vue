<template>
  <ul>
    <HijoComponent v-for="fruta in frutas" :key="fruta" :fruta="fruta" @eliminar-fruta="handleEliminar" />
  </ul>
</template>

<script>
import HijoComponent from './HijoComponent.vue';
export default {
  name: 'PadreComponent',
  // props: {},
  data: function () {
    return {
      frutas: [
        'Manzana',
        'Pera',
        'Uva',
        'Naranja',
        'Higo'
      ]
    }
  },
  // computed: {},
  methods: {
    handleEliminar(frutaEliminar) {
      console.log('eliminando una fruta', frutaEliminar)
      this.frutas = this.frutas.filter(fruta => fruta !== frutaEliminar)
    }
  },
  // watch: {},
  components: {
    HijoComponent
  },
  // mixins: [],
  // filters: {},
  // -- Lifecycle Methods
  // -- End Lifecycle Methods
}
</script>

<style scoped></style>