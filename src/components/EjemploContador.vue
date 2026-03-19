<template>
  <div>
    <h2>Contador: {{ contador }}</h2>
    <button @click="sumar(5)">Sumar 5</button>
    <button @click="contador++">Incrementar</button>
  </div>
</template>

<script>
export default {
  name: 'EjemploContador',
  // props: {},
  data() {
    return {
      contador: 0
    }
  },
  methods: {
    sumar(cantidad) {
      this.contador += cantidad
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