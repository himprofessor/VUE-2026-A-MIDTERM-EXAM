<template>
  <div>
    <h1>List of Tasks</h1>
   <h2> You have 3 tasks today </h2>
    <TaskList :tasks="tasks" />
  </div>
</template>
<script>
import TaskList from './components/TaskList.vue';

export default {
  name: 'App',
  components: { TaskList },
  data() {
    return {
      tasks: [
        { id: 1, title: "Finish Vue homework", completed: false },
        { id: 2, title: "Buy groceries", completed: true },
        { id: 3, title: "Call the dentist", completed: false },
        { id: 4, title: "Read one chapter of a book", completed: false }
      ]
    };
  }
};
</script>
<style>
.app {
  display: flex;
  flex-direction: column;
  align-items: center;  
  justify-content: flex-start;
  min-height: 100vh;
  background: #f5f5f5;
  padding: 20px;
}
header {
  text-align: center;
  margin-bottom: 20px;
}
h1,h2{
  text-align: center;
}
</style>
