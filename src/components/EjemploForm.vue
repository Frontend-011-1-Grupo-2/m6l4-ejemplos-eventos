<template>
  <input type="text" @keydown.enter="enviar" @keyup.esc="cancelar" v-model="texto">
  <button>Enviar texto</button>
</template>

<script>
export default {
  name: 'EjemploForm',
  // props: {},
  data: function () {
    return {
      texto: ''
    }
  },
  // computed: {},
  methods: {
    enviar() {
      console.log(this.texto)
    },
    cancelar() {
      this.texto = ''
    }
  },
  // watch: {},
  // components: {},
  // mixins: [],
  // filters: {},
  // -- Lifecycle Methods
  // -- End Lifecycle Methods
}
</script>

<style scoped></style>