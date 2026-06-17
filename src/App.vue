<template>
  <div class="app">
    <h1>My Tasks List</h1>
    <p>
      Total: {{ totalTasks }} | Completed: {{ completedCount }} | Pending:{{pendingCount}}
    </p>

    <TaskList :tasks="tasks" @delete="deleteTask" @complete="completeTask" />
  </div>
</template>

<script setup>
import { ref } from "vue";
import TaskList from "./components/TaskList.vue";

const tasks = ref([
  {
    id: 1,
    title: "Finish Vue homework",
    completed: false,
  },
  {
    id: 2,
    title: "Buy groceries",
    completed: true,
  },
  {
    id: 3,
    title: "Call the dentist",
    completed: false,
  },
  {
    id: 4,
    title: "Read one chapter of a book",
    completed: false,
  },
]);


function deleteTask(id) {
  // console.log(id);
  tasks.value = tasks.value.filter((task) => task.id !== id);
}

function completeTask(id) {
  console.log(id);
  // tasks.value = tasks.value.find((task) => task.id === id);
  // console.log(tasks.value);
  
  // if (tasks.value) {
  //   tasks.completed = true;
  //   console.log(tasks.completed);
  // }
}

const totalTasks = tasks.value.length;
// console.log(totalTasks);
const completedCount = tasks.value.filter((task) => task.completed).length;
const pendingCount = tasks.value.filter((task) => !task.completed).length;
</script>

<style scoped>
.app {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
  text-align: center;
}
</style>
