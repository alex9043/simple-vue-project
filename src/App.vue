<script setup>
const a = 10
let b = 'Привет'
let x = true
let d = {
  a: 1,
}
let e = "<a href='/'>link</a>"
const color = 'red'
</script>

<template>
  <header>{{ a }}</header>
  <main>{{ b }}</main>
  <div>{{ c }}</div>
  <div v-bind:class="color">{{ x }}</div>
  <div v-html="e"></div>
  <footer>{{ d.a }}</footer>
</template>

<style scoped>
.red {
  color: red;
}
</style>
