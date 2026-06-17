<template>
  <div class="app">
    <header>
      <div class="header-inner">
        <div>
          <h1 class="title">MY Tasks</h1>
          <p class="subtitle">Passerelles Numériques Cambodia</p>
        </div>
        <span class="counter">
          <span v-if="pendingTasksCount === 0">All done!</span>
          <span v-else>{{ pendingTasksCount }} tasks left to do</span>
        </span>
      </div>
    </header>

    <main>
      <TaskList :tasks="tasks" @delete-task="deleteTask" @toggle-status="toggleTaskStatus" />
    </main>

  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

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
const pendingTasksCount = computed(() => {
  return tasks.value.filter(task => !task.completed).length
})
</script>

<style scoped>
.app {
  max-width: 600px;
  margin: 40px auto;
  padding: 24px;
  background-color: #ffffff;
  border-radius: 12px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.06);
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}

header {
  margin-bottom: 24px;
}

.header-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 16px;
  border-bottom: 2px solid #f1f3f5;
}

.title {
  font-size: 1.8rem;
  font-weight: 800;
  color: #1a1b1e;
  margin: 0;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.subtitle {
  font-size: 0.85rem;
  color: #868e96;
  margin: 4px 0 0 0;
  font-weight: 500;
}

.counter {
  background-color: #e7f5ff;
  color: #228be6;
  padding: 6px 14px;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 700;
  border: 1px solid #d0ebff;
}

main {
  margin-top: 12px;
}
</style>