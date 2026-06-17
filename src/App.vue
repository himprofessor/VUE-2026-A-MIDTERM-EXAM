<template>
  <div class="app">
    <header>
      <div class="header-inner">
        <div>
          <h1 class="title">MY Tasks</h1>
          <p class="subtitle">Passerelles Numériques Cambodia</p>
        </div>
        <span class="counter">You have {{ tasks.length }} tasks today </span>
      </div>
    </header>


  </div>
</template>

<script setup>
import { ref } from 'vue'

const tasks = [
  {
    id: 1,
    title: "Finish Vue homework",
    completed: false
  },
  {
    id: 2,
    title: "Buy groceries",
    completed: true
  },
  {
    id: 3,
    title: "Call the dentist",
    completed: false
  },
  {
    id: 4,
    title: "Read one chapter of a book",
    completed: false
  }
]; 
</script>

<style scoped></style>