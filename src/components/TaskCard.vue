<script setup lang="ts">
import { defineProps, defineEmits } from 'vue'
import BaseCard from './BaseCard.vue'


interface Task {
  id: number
  title: string
  completed: boolean
}

defineProps<{
  task: Task
}>()


const emit = defineEmits<{
  (e: 'complete-task', id: number): void
  (e: 'delete-task', id: number): void
}>()
</script>

<template>

  <BaseCard>

    <div class="task-card-content">
      <div class="task-info">
        <h3 :class="{ 'text-completed': task.completed }">{{ task.title }}</h3>
        

        <span :class="['badge', task.completed ? 'badge-completed' : 'badge-pending']">
          ● {{ task.completed ? 'Completed' : 'Pending' }}
        </span>
      </div>


      <div class="task-actions">
        <button 
          v-if="!task.completed" 
          @click="emit('complete-task', task.id)" 
          class="btn btn-complete"
        >
          Complete
        </button>

        <button 
          @click="emit('delete-task', task.id)" 
          class="btn btn-delete"
        >
          Delete
        </button>
      </div>
    </div>
  </BaseCard>
</template>

<style scoped>
.task-card-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.task-info h3 {
  margin: 0 0 0.5rem 0;
  color: #2c3e50;
  font-size: 1.2rem;
}


.text-completed {
  text-decoration: line-through;
  color: #95a5a6 !important;
}

.badge {
  display: inline-block;
  padding: 0.25rem 0.6rem;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: bold;
}

.badge-pending {
  background-color: #ffeaa7;
  color: #d63031;
}

.badge-completed {
  background-color: #dff9fb;
  color: #2ecc71;
}


.task-actions {
  display: flex;
  gap: 0.5rem;
}

.btn {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
  transition: background 0.2s;
}

.btn-complete {
  background-color: #2ecc71;
  color: white;
}

.btn-complete:hover {
  background-color: #397954;
}

.btn-delete {
  background-color: #e74c3c;
  color: white;
}

.btn-delete:hover {
  background-color: #c0392b;
}
</style>
