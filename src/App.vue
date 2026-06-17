<template>
  <div id="app">
    <TaskList 
      :tasks="tasks"
      @toggle-complete="toggleTaskStatus"
      @delete-task="removeTask"
    />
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

function toggleTaskStatus(taskId) {
  const task = tasks.value.find(t => t.id === taskId);
  if (task) {
    task.completed = !task.completed;
  }
}

function removeTask(taskId) {
  tasks.value = tasks.value.filter(t => t.id !== taskId);
}


</script>
