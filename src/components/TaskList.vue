<script setup>
import TaskCard from './TaskCard.vue'
defineProps({
  tasks: Array
})

const emit = defineEmits(['delete-task', 'complete-task'])


const handleDelete = (id) => {
  emit('delete-task', id)
}
const handleComplete = (id) => {
  emit('complete-task', id)
}

</script>

<template>
  <div class="task-list">
    <TaskCard
      v-for="task in tasks"
      :key="task.id"
      :task="task"
      @delete-task="handleDelete"
      @complete-task="handleComplete" 
    />
  </div>
</template>

<style scoped>
.task-list {
  display: flex;
  flex-wrap: wrap;
}
</style>