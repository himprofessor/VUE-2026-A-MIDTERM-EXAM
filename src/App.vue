<script setup>
import { ref } from 'vue'
import TaskList from './components/TaskList.vue'

const tasks = ref([
  {
    id: 1,
    title: 'Finish Vue homework',
    completed: false
  },
  {
    id: 2,
    title: 'Buy groceries',
    completed: true

  },
  {
    id: 3,
    title: 'Call the dentist',
    completed: false
  },
  {
    id: 4,
    title: 'Read one chapter of a book',
    completed: false
  }
])

function completeTask(id) {
  const task = tasks.value.find((item) => item.id === id)
  if (task) {
    task.completed = true
  }
}

function deleteTask(id) {
  tasks.value = tasks.value.filter((item) => item.id !== id)
}

</script>

<template>
  <div class="app">
    <!-- ===================App header ===================== -->
    <header class="app-header">
      <h1>📋 My Tasks</h1>
      <p>You have {{ tasks.length }} task{{ tasks.length === 1 ? '' : 's' }} today</p>
    </header>

    <!-- =======================App body========================== -->
    <main class="app-main">
      <TaskList :tasks="tasks" @complete="completeTask" @delete="deleteTask" />
    </main>

  </div>
</template>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, "Apple Color Emoji", "Segoe UI Emoji";
  background: #f1f5f9;
  color: #172c5e;
}
</style>

<style scoped>
.app {
  max-width: 720px;
  margin: 0 auto;
  padding: 24px 16px 64px;
}

h1{
  text-align: center;
  font-family: 'Courier New', Courier, monospace;
}
p{
  text-align: center;
}
.app-header {
  margin-bottom: 18px;

  
}

.app-main{
  display: flex;
  flex-direction: column;
}

.app-header h1 {
  margin: 0 0 6px;
  font-size: 28px;
  font-weight: 700;
}

.app-header p {
  margin: 0;
  color: #475569;
  font-size: 14px;
}

</style>
