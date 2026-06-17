<script setup>
import TaskList from './components/TaskList.vue';
import{ref,computed} from 'vue';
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
  },
])

//Task Delete
const handleTaskDelete = (id) => {
  tasks.value = tasks.value.filter(task => task.id !== id)
}

//Task Complete
const handleTaskComplete = (id) => {
  const task = tasks.value.find(t => t.id === id)
  if (task) {
    task.completed = true
  }
}

//Count the task 
const completedCount = computed(() => tasks.value.filter(ts => ts.completed).length)
const pendingCount = computed(() => tasks.value.filter(ts => !ts.completed).length)
const sum = computed(() => tasks.value.filter(ts => ts.completed).length + tasks.value.filter(ts => !ts.completed).length)

</script>

<template>
<div class="app-container">
   <div class="header">
    <h1>My Task </h1>
    <p>Completed Tasks: {{ completedCount }}</p>
    <p>Pending Tasks: {{ pendingCount }}</p>
    <p>Total All Tasks: {{ sum }}</p>
  </div>
    <TaskList 
      :tasks="tasks" 
      @delete-task="handleTaskDelete"
      @complete-task="handleTaskComplete"></TaskList>
  </div>
</template>

<style scoped>
.header h1{
  color: rgb(9, 9, 86);
  font-family: 'popins', Arial, Helvetica, sans-serif;
}
</style>
