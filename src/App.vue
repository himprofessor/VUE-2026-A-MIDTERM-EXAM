<template>
  <div class="app-container">
    <div class="app-card-wrapper">
      <!-- Bonus 1: Advanced Task Counter -->
      <header class="app-header">
        <h1 class="main-title"> My Tasks</h1>
        <div class="counter-badge-group">
          <span class="count-badge badge-pending-bg"> {{ pendingCount }} Pending</span>
          <span class="count-badge badge-completed-bg"> {{ completedCount }} Completed</span>
        </div>
      </header>

      <!-- Bonus 2: Interactive Filter Tab Buttons -->
      <div class="filter-tabs">
        <button 
          @click="currentFilter = 'all'" 
          :class="['tab-btn', { active: currentFilter === 'all' }]"
        >
          All ({{ tasks.length }})
        </button>
        <button 
          @click="currentFilter = 'pending'" 
          :class="['tab-btn', { active: currentFilter === 'pending' }]"
        >
          Pending
        </button>
        <button 
          @click="currentFilter = 'completed'" 
          :class="['tab-btn', { active: currentFilter === 'completed' }]"
        >
          Completed
        </button>
      </div>

      <hr class="divider" />

      <!-- Pass the filteredTasks array instead of the raw array -->
      <TaskList 
        :tasks="filteredTasks" 
        @modify-status="handleCompleteToggle"
        @remove-item="handleDeleteTask"
      />
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import TaskList from './components/TaskList.vue';
const tasks = ref([
  { id: 1, title: "Finish Vue homework", completed: false },
  { id: 2, title: "Buy groceries", completed: true },
  { id: 3, title: "Call the dentist", completed: false },
  { id: 4, title: "Read one chapter of a book", completed: false }
]);

const currentFilter = ref('all');

const pendingCount = computed(() => tasks.value.filter(t => !t.completed).length);
const completedCount = computed(() => tasks.value.filter(t => t.completed).length);
const filteredTasks = computed(() => {
  if (currentFilter.value === 'pending') {
    return tasks.value.filter(t => !t.completed);
  }
  if (currentFilter.value === 'completed') {
    return tasks.value.filter(t => t.completed);
  }
  return tasks.value; // 'all'
});

const handleCompleteToggle = (id) => {
  const targetTask = tasks.value.find(t => t.id === id);
  if (targetTask) targetTask.completed = !targetTask.completed;
};
const handleDeleteTask = (id) => {
  tasks.value = tasks.value.filter(t => t.id !== id);
};
</script>
<style>
body {
  margin: 0;
  background-color: #f1f5f9;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  padding: 40px 20px;
}

.app-container {
  display: flex;
  justify-content: center;
}

.app-card-wrapper {
  background-color: #ffffff;
  border-radius: 16px;
  border: 1px solid #e2e8f0;
  width: 100%;
  max-width: 500px; 
  padding: 32px;
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.05);
}

.app-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 20px;
}

.main-title {
  margin: 0;
  font-size: 28px;
  color: #0f172a;
}

.counter-badge-group {
  display: flex;
  gap: 8px;
}

.count-badge {
  font-size: 13px;
  font-weight: 600;
  padding: 6px 12px;
  border-radius: 20px;
}

.badge-pending-bg {
  background-color: #fef3c7;
  color: #d97706;
}

.badge-completed-bg {
  background-color: #dcfce7;
  color: #15803d;
}
.filter-tabs {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
}

.tab-btn {
  padding: 8px 16px;
  font-size: 14px;
  font-weight: 500;
  color: #64748b;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s;
}

.tab-btn:hover {
  background: #f1f5f9;
  color: #0f172a;
}

.tab-btn.active {
  background: #0f172a;
  color: #ffffff;
  border-color: #0f172a;
}

.divider {
  border: 0;
  height: 1px;
  background-color: #e2e8f0;
  margin: 0 0 24px 0;
}
</style>
