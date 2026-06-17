<script setup>
import TaskCard from './TaskCard.vue';
import { ref, computed } from 'vue';
const props = defineProps({
  tasks: {
    type: Array,
    required: true
  }
})


const emit = defineEmits(['delete-task', 'complete-task'])


</script>

<template>

<div class="task-list">
<TaskCard v-for="task in tasks" :key="task.id" :task="task" @delete="$emit('delete-task', $event)"  @complete="$emit('complete-task', $event)"></TaskCard>
</div>

</template>

<style scoped>


</style>