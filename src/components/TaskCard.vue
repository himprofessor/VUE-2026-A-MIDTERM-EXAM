<script setup>
import BaseCard from './BaseCard.vue'

const props = defineProps({
  task: Object
})

const emit = defineEmits([
  'complete-task',
  'delete-task'
])

function completeTask() {
  emit('complete-task', props.task.id)
}

function deleteTask() {
  emit('delete-task', props.task.id)
}
</script>

<template>
  <BaseCard>
    <div class="task-header">
          <h3>{{ task.title }}</h3>

    <span v-if="task.completed" class="badge completed">
      Completed
    </span>

    <span v-else class="badge pending">
      Pending
    </span>

    <button class="complete-btn" @click="completeTask">
      Complete
    </button>

    <button class="delete-btn" @click="deleteTask">
      Delete
    </button>
    </div>
  </BaseCard>
</template>

<style scoped>
.badge {
  display: inline-block;
  padding: 6px 12px;
  border-radius: 20px;
  font-size: 14px;
  margin-bottom: 15px;
}

.completed {
  background: #d4edda;
}

.pending {
  background: #fff3cd;
}

button {
  padding: 8px 14px;  
  margin-right: 10px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
.complete-btn {
  background: #28a745;
  color: white;
}

.delete-btn {
  background: #dc3545;
  color: white;
}
.task-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.actions {
  margin-top: 15px;
}
</style>