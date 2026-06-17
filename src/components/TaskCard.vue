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
    <h3>{{ task.title }}</h3>

    <p v-if="task.completed">
      Status: Completed
    </p>

    <p v-else>
      Status: Pending
    </p>

    <button @click="completeTask">
      Complete
    </button>

    <button @click="deleteTask">
      Delete
    </button>
  </BaseCard>
</template>

