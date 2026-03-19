<template>
  <li @click="eliminar">{{ fruta }}</li>
</template>

<script>
export default {
  name: 'HijoComponent',
  props: ['fruta'],
  data: function () {
    return {}
  },
  // computed: {},
  methods: {
    eliminar() {
      this.$emit('eliminar-fruta', this.fruta)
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