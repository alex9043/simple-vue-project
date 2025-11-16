<script setup>
const number = 5
const ok = true
const message = 'Test message a a a a'
</script>

<template>
  <div>{{ number + 1 }}</div>

  <div>{{ ok ? 'YES' : 'NO' }}</div>

  <div>{{ message.split('').reverse().join('') }}</div>
</template>

<style scoped></style>
