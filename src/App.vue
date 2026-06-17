<script setup>
import TaskList from './components/TaskList.vue';
import{ref} from 'vue';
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

const handleTaskDelete = (id) => {
  tasks.value = tasks.value.filter(task => task.id !== id)
}
const handleTaskComplete = (id) => {
  const task = tasks.value.find(t => t.id === id)
  if (task) {
    task.completed = true
  }
}

</script>

<template>
<div class="app-container">
    <h1>My Task </h1>
    <TaskList 
      :tasks="tasks" 
      @delete-task="handleTaskDelete"
      @complete-task="handleTaskComplete"></TaskList>
  </div>
</template>

<style scoped></style>
