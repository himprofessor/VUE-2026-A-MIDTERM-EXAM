<script setup>
import { ref } from "vue"

import TaskList from "./components/TaskList.vue"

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
    title: "Call dentist",
    completed: false
  }
])

function completeTask(id){
  const task = tasks.value.find(
    item => item.id === id
  )
  task.completed = true
}

function deleteTask(id){
  tasks.value = tasks.value.filter(
    item => item.id !== id
  )

}

</script>
<template>

  <div class="app">
      <h1> My Tasks</h1>
      <TaskList
      :tasks="tasks"
        @complete="completeTask"
        @delete="deleteTask"
      />
  </div>
</template>

<style>
  .app{
    width:500px;
    margin:auto;
    font-family:Arial;
  }
  header{
    text-align:center;
    margin-bottom:25px;
  }
  h1{
    min-height:10vh;
    display:flex;
    justify-content:center;
    padding-top:50px;
  }
  body{
    margin:0;
    background:#8cd0df;
    font-family:Arial;
  }
  .app-container{
    width:650px;
    margin:50px auto;
    background:white;
    border-radius:12px;
    box-shadow:0 5px 20px #ddd;
    overflow:hidden;
  }

</style>
