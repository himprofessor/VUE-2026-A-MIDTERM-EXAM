<script setup>
import BaseCard from './BaseCard.vue'

const props = defineProps({
  task: {
    type: Object,
    required: true
  }
})

const emit = defineEmits([
  'complete-task',
  'delete-task'
])

const completeTask = () => {
  emit('complete-task', props.task.id)
}

const deleteTask = () => {
  emit('delete-task', props.task.id)
}
</script>

<template>
  <BaseCard>
    <div class="task-card">

      <h3>{{ task.title }}</h3>

      <div class="status-section">
        Status:

        <span
          class="badge"
          :class="task.completed ? 'completed' : 'pending'"
        >
          {{ task.completed ? 'Completed' : 'Pending' }}
        </span>
      </div>

      <div class="buttons">
        <button
          class="complete-btn"
          @click="completeTask"
          :disabled="task.completed"
        >
          Complete
        </button>

        <button
          class="delete-btn"
          @click="deleteTask"
        >
          Delete
        </button>
      </div>

    </div>
  </BaseCard>
</template>

<style scoped>
.task-card {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.status-section {
  font-weight: 500;
}

.badge {
  padding: 5px 10px;
  border-radius: 20px;
  margin-left: 10px;
  color: white;
  font-size: 14px;
}

.pending {
  background-color: orange;
}

.completed {
  background-color: green;
}

.buttons {
  display: flex;
  gap: 10px;
}

.complete-btn,
.delete-btn {
  border: none;
  padding: 5px px;
  border-radius: 5px;
  cursor: pointer;
  color: white;
}

.complete-btn {
  background-color: #2196f3;
}

.complete-btn:disabled {
  background-color: gray;
  cursor: not-allowed;
}

.delete-btn {
  background-color: #f44336;
}
</style>