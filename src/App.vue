<template>
  <div class="app">
    <header class="app-header">
      <h1>Task Management App</h1>
    </header>

    <TaskList
    :tasks="tasks"
    @complete-task="markComplete"
    @delete-task="deleteTask"
    />
  </div>
</template>

<script>
import TaskList from './components/TaskList.vue';
export default {
  name: 'App',
  components: {
    TaskList
  },

  data() {
    return{
      tasks: [
        {
          id: 1,
          title: 'Finish Vue homework',
          completed: false
        },
        { 
          id: 2,
          title: 'Buy groceries',
          completed: true
        },
        {
          id: 3,
          title: 'Call the dentist',
          completed: false
        },
        {
          id: 4,
          title: 'Read one chapter of a book',
          completed: false
        }
      ]
    }
  },

  methods: {
    markComplete(taskId) {
      const task = this.tasks.find(t => t.id === taskId)
      if (task) {
        task.completed = true
      }
    },
    
    deleteTask(taskId) {
      this.tasks = this.tasks.filter(t => t.id !== taskId)
    }
  }
}
</script>

<style>
body {
  font-family: Arial, sans-serif;
  background-color: #f0f2f5;
  padding: 20px;
}

.app {
  max-width: 600px;
  margin: 0 auto;
}

.app-header {
  margin-bottom: 20px;
}

.app-header h1 {
  font-size: 24px;
  color: #000000;
}
</style>
