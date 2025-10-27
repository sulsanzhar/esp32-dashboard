<script setup lang="ts">
import ESP32Dashboard from "./components/ESP32Dashboard.vue";
</script>

<template>
  <div id="app">
    <ESP32Dashboard />
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
  background: #f5f5f5;
  overflow-x: hidden;
}

#app {
  min-height: 100vh;
}
</style>
