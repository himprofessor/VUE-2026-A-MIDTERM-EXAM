<script setup>
import { ref, computed } from "vue";
import TaskList from "./components/TaskList.vue";
import TaskCard from "./components/TaskCard.vue";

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

const newTaskTitle = ref("");

const successMessage = ref("");

const triggerSuccess = (message) => {
  successMessage.value = message;
  setTimeout(() => {
    successMessage.value = "";
  }, 2000);
};

const addTask = () => {
  if (newTaskTitle.value.trim() === "") return;

  const newTask = {
    id: Date.now(),
    title: newTaskTitle.value.trim(),
    completed: false,
  };

  tasks.value.push(newTask);
  triggerSuccess(`Successfully added: "${newTask.title}"! `);
  newTaskTitle.value = "";
};

const completeTask = (id) => {
  const task = tasks.value.find((t) => t.id === id);
  if (task) {
    task.completed = true;
    triggerSuccess(`Successfully completed: "${task.title}"`);
  }
};

const deleteTask = (id) => {
  const taskToDelete = tasks.value.find((t) => t.id === id);
  const title = taskToDelete ? taskToDelete.title : "";

  tasks.value = tasks.value.filter((task) => task.id !== id);

  triggerSuccess(`Successfully delete: "${title}"!`);
};
const pendingTasksCount = computed(() => {
  return tasks.value.filter((task) => !task.completed).length;
});
</script>

<template>
  <div class="container">
    <h1>My Tasks</h1>
<p v-if="tasks.length > 0">You have {{ pendingTasksCount }} tasks today</p>    <p v-else>No tasks planned for today</p>

    <div v-if="successMessage" class="alert-success">
      {{ successMessage }}
    </div>
    <TaskList
      v-if="tasks.length > 0"
      :tasks="tasks"
      @delete-task="deleteTask"
      @complete-task="completeTask"
    />
    <div v-else class="empty-state">
      <h2>No tasks left</h2>
      <p>Enjoy your free time.</p>
    </div>
    <div v-if="showTask" class="detail-view-overlay">
      <h2>Detail View:</h2>
      <TaskCard
        :task="showTask"
        @delete-task="deleteTask"
        @complete-task="completeTask"
      />
      <h2>🎉 No tasks left!</h2>
      <p>Enjoy your free time or add a new task above.</p>
    </div>
  </div>
</template>

<style lang="scss" scoped></style>
