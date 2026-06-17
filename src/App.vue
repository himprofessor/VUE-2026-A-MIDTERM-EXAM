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

const completeTask = (id) => {
  const task = tasks.value.find(task => task.id === id)

  if (task) {
    task.completed = true
  }
}

const deleteTask = (id) => {
  tasks.value = tasks.value.filter(task => task.id !== id)
}
</script>

<template>
  <div class="container">
    <header class="header">
      <h1>📋 My Tasks</h1>
      <p>You have {{ tasks.length }} tasks today</p>
    </header>

    <TaskList
      :tasks="tasks"
      @complete-task="completeTask"
      @delete-task="deleteTask"
    />
  </div>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  background-color: black;
}

body {
  background: #f4f6f8;
  font-family: Arial, Helvetica, sans-serif;
}

.container {
  max-width: 600px;
  margin: 40px auto;
  padding: 20px;
}

.header {
  text-align: center;
  margin-bottom: 30px;
}

.header h1 {
  margin-bottom: 10px;
  color: white;
}

.header p {
  color: white;
}
</style>