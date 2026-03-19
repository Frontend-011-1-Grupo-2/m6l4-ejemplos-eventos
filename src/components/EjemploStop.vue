<template>
  <h1>Ejemplo Stop</h1>
  <div id="div1" @click="clickDiv1">
    <p>Div 1</p>
    <div id="div2" @click.stop="clickDiv2">
      Div 2
    </div>
  </div>
</template>

<script>
export default {
  name: 'EjemploStop',
  // props: {},
  data: function () {
    return {}
  },
  // computed: {},
  methods: {
    clickDiv1() {
      console.log('Click en el div 1')
    },
    clickDiv2() {
      console.log('Click en el div 2')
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

<style scoped>
#div1 {
  background-color: aqua;
  height: 250px;
  width: 250px;
  border: 1px solid black;
  border-radius: 5px;
  display: grid;
  place-content: center;
}

#div2 {
  background-color: black;
  color: white;
  height: 100px;
  width: 100px;
  border-radius: 5px;
}
</style>