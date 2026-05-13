<script setup>
const appName = 'Meal Logger'
const description = '記錄每天的餐點、地點、評分和心情！'
</script>

<template>
  <main>
    <h1>{{ appName }}</h1>
    <p>{{ description }}</p>
  </main>
</template>

<style scoped>
main {
  padding: 40px;
  font-family: Arial, sans-serif;
}

h1 {
  color: #42b883;
}
</style>
