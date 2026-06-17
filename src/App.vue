<script setup>
import { ref } from 'vue'
import TaskList from './components/TaskList.vue'
const tasks = ref([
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
])
</script>

<template>
  <main class="app-container">
    <TaskList 
      :tasks="tasks" 
      @toggle-task="handleToggle" 
      @delete-task="handleDelete" 
    />
    <!-- <p>
      Visit <a href="https://vuejs.org/" target="_blank" rel="noopener">vuejs.org</a> to read the
      documentation
    </p> -->
  </main>
</template>

<style scoped>
body {
  font-family: sans-serif;
  background-color: #f9f9f9;
  color: #333;
}
.app-container {
  max-width: 500px;
  margin: 40px auto;
  padding: 0 20px;
}
</style>

