<!-- src/App.vue -->
<script setup>
import { ref } from 'vue'
import TaskList from './components/TaskList.vue'

const cards = ref([
  {
    id: 1,
    title: 'Buy groceries',
    status: 'Completed'
  },

])

const handleComplete = (id) => {
  const task = cards.value.find(item => item.id === id)
  if (task) {
    task.status = 'Completed'
  }
}

const handleDelete = (id) => {
  cards.value = cards.value.filter(item => item.id !== id)
}
</script>

<template>
  <main class="app-view">
    <h1>Finish Vue homework</h1>
    
    <!-- Renders your custom layout grid list -->
    <TaskList 
      :cards="cards" 
      @complete-task="handleComplete"
      @delete-task="handleDelete"
    />
  </main>
</template>

<style>
.app-view {
  max-width: 1000px;
  margin: 40px auto;
  text-align: center;
  font-family: Arial, sans-serif;
}
h1 {
  color: #0f172a;
  margin-bottom: 30px;
}
</style>
