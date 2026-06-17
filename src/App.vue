<script setup>
import { ref } from 'vue';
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

const selectedTask = (null);

const completeTask = (task) => {
  selectedTask.value = task;

};


const deleteTask = (id) => {
  tasks.value = tasks.value.filter(
    task => task.id !== id
  );

  if (
    selectedTask.value &&
    selectedTask.value.id === id
  ) {
    selectedTask.value = null;
  }
}
</script>

<template>
  <header>
    <h1>
      My Task
    </h1>
  </header>
  <TaskList :tasks="tasks" @complete-task="completeTask" @delete-task="deleteTask" />
</template>


<style>
h1{
  text-align: center;
}
</style>