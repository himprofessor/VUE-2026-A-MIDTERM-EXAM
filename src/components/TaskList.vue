<script setup lang="ts">
import { defineProps, defineEmits } from 'vue'
import TaskCard from './TaskCard.vue'

interface Task {
  id: number
  title: string
  completed: boolean
}

defineProps<{
  tasks: Task[]
}>()

const emit = defineEmits<{
  (e: 'complete-task', id: number): void
  (e: 'delete-task', id: number): void
}>()
</script>

<template>
  <div class="task-list-container">
    

    <div v-if="tasks.length > 0" class="task-list">
      <TaskCard 
        v-for="task in tasks" 
        :key="task.id" 
        :task="task"
        @complete-task="emit('complete-task', $event)"
        @delete-task="emit('delete-task', $event)"
      />
    </div>

    <div v-else class="empty-state">
      <div class="empty-icon">🎉</div>
      <img class="gif" src="https://i.pinimg.com/originals/bc/a4/c2/bca4c235c5246737e5fd8a24fac5a787.gif" alt="congratulation">
      <h2>No tasks left!</h2>
      <p>Enjoy your free time.</p>
    </div>

  </div>
</template>

<style scoped>
.gif{
    width:200px;
}
.empty-state {
  text-align: center;
  padding: 3rem 1rem;
  background-color: #fcf8f8;
  border-radius: 8px;
  border: 2px dashed #19bc42;
  color: #7f8c8d;
}

.empty-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.empty-state h2 {
  margin: 0 0 0.5rem 0;
  color: #2c3e50;
}
</style>
