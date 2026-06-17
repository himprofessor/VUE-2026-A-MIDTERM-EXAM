<template>
  <div class="app-viewport">
    <header class="app-header">
      <div class="title-block">
        <h1>My Tasks</h1>
      </div>
      <p class="counter-text">You have {{ tasks.length }} tasks today</p>
      <hr class="divider" />
    </header>
    <main>
      <TaskList 
        :tasks="tasks"
        @bubble-complete="markTaskComplete"
        @bubble-delete="executeTaskDeletion"
      />
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import TaskList from './components/TaskList.vue';

const tasks = ref([
  { id: 1, title: "Finish Vue homework", completed: false },
  { id: 2, title: "Buy groceries", completed: true },
  { id: 3, title: "Call the dentist", completed: false },
  { id: 4, title: "Read one chapter of a book", completed: false }
]);


const markTaskComplete = (targetId) => {
  const match = tasks.value.find(task => task.id === targetId);
  if (match) {
    match.completed = true;
  }
};

const executeTaskDeletion = (targetId) => {
  tasks.value = tasks.value.filter(task => task.id !== targetId);
};
</script>

<style>
.app-viewport {
  max-width: 480px;
  margin: 3rem auto;
  padding: 0 1rem;
  font-family:sans-serif;
  color: #333;
}
.app-header
{ 
  margin-bottom: 1.5rem; 
}
.title-block 
{
  display: flex; 
  align-items: center;
  gap: 10px; 
}
.title-block h1 
{ 
  font-size: 1.6rem; 
  margin: 0; color: 
  #121a61; 
}

.counter-text 
{
  margin: 0.25rem 0 0 0; 
  color: #666; 
  font-size: 1rem; 
}
.divider 
{ 
  border: 0; 
  border-top: 1px solid #ccc; margin-top: 
  1rem; 
  }
</style>
