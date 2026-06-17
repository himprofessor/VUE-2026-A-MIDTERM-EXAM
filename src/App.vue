<template>
  <div class="app">
    <header class="header">
      <h1 class="title">📋 My Tasks</h1>
      <span class="counter" v-if="tasks.length > 0">You have {{ tasks.length }} tasks today</span>
    </header>
    <TaskList :tasks="tasks" @complete="completeTask" @delete="deleteTask" />
  </div>
</template>

<script setup>
import { ref } from "vue"
import TaskList from "./components/TaskList.vue";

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

function completeTask(task) {
  const select= tasks.value.find(t=>t.id === task.id)
  if (select){
    select.completed = true
  }
}

function deleteTask(id) {
  tasks.value = tasks.value.filter(t => t.id !== id)
}
</script>

<style scoped>
.app {
  max-width: 560px;
  margin: 2.5rem auto;
  padding: 0 1rem;
}

.header {
  display: flex; 
  align-items: center;
  justify-content: space-between;
  margin-bottom: 1.5rem;
}

.title {
  font-size: 1.5rem;
  font-weight: 700;
  color: #1a202c;
}

.counter {
  font-size: 0.85rem;
  background: #e0e7ff;
  color: #4f46e5;
  padding: 0.3rem 0.75rem;
  border-radius: 999px;
  font-weight: 600;
}
</style>
