<template>
  <h1>Ejemplo input</h1>
  <div>
    <input type="text" @input="manejarInput">
    <button @click="manejarClick">Guardar</button>
  </div>
</template>

<script>
export default {
  name: 'EjemploInput',
  // props: {},
  data: function () {
    return {}
  },
  // computed: {},
  methods: {
    // inputHandler, submitHandler, clickHandler
    // handleClick, handleSubmit, handleInput
    // onClick, onSubmit, onHandle
    manejarClick() {
      console.log('Usted hizo click')
    },
    manejarInput(event) {
      console.log(event.target.value)
    },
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