<script>
import EjemploInput from './components/EjemploInput.vue';
import EjemploContador from './components/EjemploContador.vue';
import EjemploStop from './components/EjemploStop.vue';
import EjemploForm from './components/EjemploForm.vue';
import PadreComponent from './components/PadreComponent.vue';

export default {
  name: 'App',
  components: {
    EjemploInput,
    EjemploContador,
    EjemploStop,
    EjemploForm,
    PadreComponent
  }
}
</script>

<template>
  <EjemploInput />
  <hr>
  <EjemploContador />
  <hr>
  <EjemploStop />
  <hr>
  <EjemploForm />
  <hr>
  <PadreComponent />
</template>

<style scoped></style>
