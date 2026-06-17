<template>
    <BaseCard>
        <!-- student info -->
        <div class="task-card">
            <div class="task-info">
                <h3 :class="['task-title', { completed: task.completed }]">
                    {{ task.title }}
                </h3>
                <div class="badge-container">
                    <span :class="['badge', task.completed ? 'completed' : 'pending']">
                        <span class="badge-dot"></span>
                        {{ task.completed ? 'Completed' : 'Pending' }}
                    </span>
                </div>
            </div>
            <div class="task-actions">
                <button :class="task.completed ? 'btn-undo' : 'btn-complete'" @click="$emit('toggle-status', task.id)">
                    {{ task.completed ? 'Undo' : 'Complete' }}
                </button>
                <button class="btn-delete" @click="$emit('delete-task', task.id)">
                    Delete
                </button>
            </div>
        </div>
    </BaseCard>
</template>

<script setup>
import { ref } from 'vue'
import BaseCard from './BaseCard.vue';

// emit events
const emit = defineEmits(['delete-task', 'toggle-status']);

const props = defineProps({
    task: {
        type: Object,
        required: true
    }
})
</script>


<style scoped>
.task-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
}
.task-info {
  display: flex;
  flex-direction: column;
  gap: 8px;
  flex: 1;
}

.task-title {
  margin: 0;
  font-size: 1.05rem;
  font-weight: 600;
  color: #1a1b1e;
  line-height: 1.4;
}

.task-title.completed {
  text-decoration: line-through;
  color: #adb5bd;
}

.badge-container {
  display: flex;
  align-items: center;
}


.badge {
  display: inline-flex;
  align-items: center;
  gap: 6px; 
  padding: 4px 10px;
  border-radius: 6px;
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.badge-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
}

.badge.pending {
  background-color: #fff9db;
  color: #f59f00;
  border: 1px solid #fff3bf;
}
.badge.pending .badge-dot {
  background-color: #f59f00;
}

.badge.completed {
  background-color: #ebfbee;
  color: #40c057;
  border: 1px solid #d3f9d8;
}
.badge.completed .badge-dot {
  background-color: #40c057;
}

.task-actions {
  display: flex;
  align-items: center;
  gap: 8px;
}

button {
  padding: 8px 14px;
  border-radius: 6px;
  font-size: 0.85rem;
  font-weight: 600;
  border: none;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-complete {
  background-color: #228be6;
  color: white;
}
.btn-complete:hover {
  background-color: #1c7ed6;
}

.btn-undo {
  background-color: #f1f3f5;
  color: #495057;
}
.btn-undo:hover {
  background-color: #e9ecef;
}

.btn-delete {
  background-color: #fff5f5;
  color: #fa5252;
  border: 1px solid #ffe3e3;
}
.btn-delete:hover {
  background-color: #ffe3e3;
}
</style>