<template>
  <div class="app-container">
    <header>
      <h1>Task Management App</h1>
    </header>

    <main class="content">
      <section class="task-section">
        <TaskList :tasks="tasks" @complete="toggleStatus" @delete="deleteTask" @select="selectTask"/>
      </section>

      <div v-if="taskseleted" class="detail-section">

        <div class="detail-card">
          <h2>Task Details</h2>
          <hr />

          <div class="detail-item">
            <label>ID:</label>
            <span>{{ taskseleted.id }}</span>
          </div>

          <div class="detail-item">
            <label>Title:</label>
            <span>{{ taskseleted.title }}</span>
          </div>

          <div class="detail-item">
            <label>Status:</label>
            <span  :class="['status-text', taskseleted.completed ? 'completed' : 'pending']">
              {{ taskseleted.completed ? 'Completed' : 'Pending' }}
            </span>
          </div>
          
          <button class="close-btn" @click="taskseleted = null">Close Details</button>
        </div>

      </div>
    </main>
  </div>
</template>

<script setup>
import { ref } from "vue";
import TaskList from "./components/TaskList.vue";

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

const taskseleted = ref(null);

const selectTask = (task) => {
  taskseleted.value = task;
};

const toggleStatus = (task) => {
  task.completed = !task.completed;
};
</script>

<style scoped>
header h1 {
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 30px;
}

.detail-card {
  border: 2px solid rgb(36, 36, 195);
  padding: 8px;
  width: 300px;
  margin: 8px;
  border-radius: 8px;
}
.detail-item{
  padding: 4px;
  margin: 4px 0px;
}
.close-btn{
  color: white;
  background: red;
  border: none;
  padding: 6px;
  cursor: pointer;
}
</style>
