<script setup>
import BaseCard from './BaseCard.vue';

const props = defineProps({
  task: {
    type: Object,
    required: true
  }
});

const emit = defineEmits(['complete', 'delete-task']);
</script>

<template>
  <BaseCard>
    <div>
      <h3>{{ task.title }}</h3>
      <span v-if="task.isCompleted" class="badge done">Done</span>
    </div>
    <p class="pending">Status:<span :class="{'pending-dot': !task.isCompleted}"></span>{{ task.isCompleted ? 'Completed' : 'Pending' }} </p>
    <button class="complete" v-if="!task.isCompleted" @click="emit('complete', task.id)">Complete</button>
    <button class="delete" @click="emit('delete-task', task.id)">Delete</button>
  </BaseCard>
</template>
