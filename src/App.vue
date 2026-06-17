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

    <main>
      <TaskList :tasks="tasks" @delete-task="deleteTask" @toggle-status="toggleTaskStatus" 
 />
    </main>

  </div>
</template>

<script setup>
import { ref } from 'vue'

import TaskList from './components/TaskList.vue';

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
]);

const selectedTask = ref(null)

function deleteTask(id) {
  tasks.value = tasks.value.filter(t => t.id !== id)

  if (selectedTask.value?.id === id) {
    selectedTask.value = null
  }
}

function toggleTaskStatus(id) {
  tasks.value = tasks.value.map(task => {
    if (task.id === id) {
      return { ...task, completed: !task.completed };
    }
    return task;
  });
}
</script>

<style scoped></style>