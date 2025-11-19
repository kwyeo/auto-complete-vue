<template>
  <div id="app">
    <AutoMain/>
  </div>
</template>

<script>
import AutoMain from './views/AutoMain.vue';

export default {
  name: 'App',
  components: {
    AutoMain
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
