<template>
  <div class="app-container">
    <header class="app-header">
      <h1> 📋 My Tasks</h1>
      <p>You have {{ tasks.length }} tasks today</p>
    </header>

    <TaskList :tasks="tasks" @complete-task="completeTask" @delete-task="deleteTask" />
  </div>
</template>


<script>
import TaskList from './components/TaskList.vue'

export default {
  components: {
    TaskList
  },
  data() {
    return {
      tasks: [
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
      ]
    }
  },
  methods: {
    completeTask(taskId) {
      const task = this.tasks.find(t => t.id === taskId)
      if (task) {
        task.completed = !task.completed
      }
    },
    deleteTask(taskId) {
      this.tasks = this.tasks.filter(t => t.id !== taskId)
    }
  }
}
</script>


<style scoped>
.app-container {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.app-header {
  text-align: center;
  margin-bottom: 30px;
  border-bottom: 2px solid #ccc;
  padding-bottom: 15px;
}

.app-header h1 {
  margin: 0;
  color: #333;
}

.app-header p {
  margin: 10px 0 0 0;
  color: #666;
}
</style>
