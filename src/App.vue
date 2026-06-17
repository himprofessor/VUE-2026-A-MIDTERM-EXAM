<script setup lang="ts">
import { ref, computed } from 'vue'
import TaskList from './components/TaskList.vue'

interface Task {
  id: number
  title: string
  completed: boolean
}

const tasks = ref<Task[]>([
  { id: 1, title: 'Finish Vue homework', completed: false },
  { id: 2, title: 'Buy groceries', completed: false },
  { id: 3, title: 'Clean the room', completed: true }
])

const pendingTasksCount = computed(() => {
  return tasks.value.filter(task => !task.completed).length
})


const handleCompleteTask = (id: number) => {
  const task = tasks.value.find(t => t.id === id)
  if (task) {
    task.completed = true
  }
}


const handleDeleteTask = (id: number) => {
  tasks.value = tasks.value.filter(t => t.id !== id)
}
</script>

<template>
  <div class="app-wrapper">

    <header class="app-header">
      <h1>📋 My Tasks</h1>
      <p v-if="tasks.length > 0">
        You have <strong>{{ pendingTasksCount }}</strong> pending task{{ pendingTasksCount !== 1 ? 's' : '' }} today
      </p>
      <p v-else>All done for today!</p>
    </header>


    <main class="app-content">
      <TaskList 
        :tasks="tasks" 
        @complete-task="handleCompleteTask"
        @delete-task="handleDeleteTask"
      />
    </main>
  </div>
</template>

<style>

body {
  margin: 0;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f8f9fa;
  color: #333;
  display: flex;
  justify-content: center;
  padding: 2rem 1rem;
  width: 100%;
}

#app {
  width: 100%;
  max-width: 1000px;
}

.app-wrapper {
 
  background-color: #f1f2f6;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 10px 20px rgba(0,0,0,0.05);
}

.app-header {
  background-color: #2c3e50;
  color: white;
  padding: 2rem;
  text-align: center;
}

.app-header h1 {
  margin: 0 0 0.5rem 0;
  font-size: 2rem;
}

.app-header p {
  margin: 0;
  opacity: 0.9;
}

.app-content {
  width: 400px;
  padding: 2rem;
}
</style>
