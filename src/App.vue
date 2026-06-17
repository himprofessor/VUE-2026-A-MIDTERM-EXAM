<script setup>
import { ref } from "vue";
import TaskList from './components/TaskList.vue';

const selectedTask = ref(null)

function deleteTask(task){
  selectedTask.value = task
}

function completeTask(task){
  selectedTask.value = task
}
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
</script>

<template>
  <h1>📋 My Tasks</h1>
  <p>You have 4 tasks today</p>
  <TaskList :tasks="tasks" @delete="deleteTask" @complete="completeTask"/>
</template>
