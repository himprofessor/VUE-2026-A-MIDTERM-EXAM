
<script setup>
import { defineProps, defineEmits } from 'vue'
import TaskCard from './TaskCard.vue'

defineProps({
    cards: Array
})

const emit = defineEmits([
    'complete-task', 
    'delete-task'
])
</script>

<template>
  <div class="task-grid">
    <TaskCard 
      v-for="item in cards" 
      :key="item.id" 
      :card="item" 
      @complete="(id) => emit('complete-task', id)" 
      @delete="(id) => emit('delete-task', id)" 
    />
  </div>
</template>

<style scoped>
.task-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  justify-content: center;
  padding: 10px;
}
</style>
