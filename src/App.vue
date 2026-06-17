<script setup>
import {ref} from 'vue';
import TaskList from './TaskList.vue';
const tasks = [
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
];

const selectTask = ref(null);

function completeTask(taskId) {
  const task = tasks.value.find(t => t.id === taskId);
  if (task) task.isCompleted = true;
}

function deleteTask(id) {
  if (!tasks.value) return;
  tasks.value = tasks.value.filter(s => s.id !== id);
}
</script>
<template>
  <h1>My tasks</h1>
  <TaskList 
    :tasks="tasks" 
    @complete-task="completeTask" 
    @delete-task="deleteTask" 
  />
</template>
 