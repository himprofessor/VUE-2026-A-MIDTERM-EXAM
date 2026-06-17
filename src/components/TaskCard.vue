<template>
  <!-- Nested inside our reusable BaseCard component -->
  <BaseCard>
    <div class="task-card-content" :class="{ 'completed-opacity': task.completed }">
      <h3 class="task-title">{{ task.title }}</h3>
      
      <!-- Status Badge -->
      <div class="status-container">
        <span class="status-text">Status: </span>
        <span :class="['badge', task.completed ? 'badge-completed' : 'badge-pending']">
          ● {{ task.completed ? 'Completed' : 'Pending' }}
        </span>
      </div>

      <!-- Action Buttons -->
      <div class="button-group">
        <button 
          @click="$emit('toggle-complete', task.id)" 
          class="btn btn-complete"
        >
          {{ task.completed ? 'Mark Pending' : 'Complete' }}
        </button>
        <button 
          @click="$emit('delete-task', task.id)" 
          class="btn btn-delete"
        >
          Delete
        </button>
      </div>
    </div>
  </BaseCard>
</template>

<script setup>
import BaseCard from './BaseCard.vue';
defineProps({
  task: {
    type: Object,
    required: true
  }
});

// Explicit emit up declarations
defineEmits(['toggle-complete', 'delete-task']);
</script>

<style scoped>
.task-card-content {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.completed-opacity .task-title {
  text-decoration: line-through;
  color: #94a3b8;
}

.task-title {
  margin: 0;
  font-size: 18px;
  color: #1e293b;
}

.status-container {
  font-size: 14px;
}

.status-text {
  color: #64748b;
}
.badge {
  font-weight: 700;
  padding: 4px 10px;
  border-radius: 6px;
  font-size: 12px;
  display: inline-block;
}
.badge-pending {
  background-color: #fef3c7;
  color: #d97706;
}

.badge-completed {
  background-color: #dcfce7;
  color: #16a34a;
}

.button-group {
  display: flex;
  gap: 8px;
  margin-top: 4px;
}

.btn {
  padding: 6px 12px;
  font-size: 13px;
  font-weight: 500;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  cursor: pointer;
  background-color: #ffffff;
  transition: background-color 0.2s;
}

.btn-complete:hover {
  background-color: #f0fdf4;
  border-color: #bbf7d0;
  color: #16a34a;
}

.btn-delete:hover {
  background-color: #fef2f2;
  border-color: #fecaca;
  color: #dc2626;
}
</style>
