<template>

  <BaseCard>

    <div class="card">
      <div class="top">
        <span class="title" :class="{ done: task.completed }">{{ task.title }}</span>
        <span class="badge" :class="task.completed ? 'badge--done' : 'badge--pending'">
          {{ task.completed ? '✅ Completed' : '⏳ Pending' }}
        </span>
      </div>

      <div class="actions">
        <button
          class="btn btn--complete"
          :disabled="task.completed"
          @click="$emit('complete', task.id)"
        >
          {{ task.completed ? 'Done!' : 'Complete' }}
        </button>
        <button class="btn btn--delete" @click="$emit('delete', task.id)">
          Delete
        </button>
      </div>
    </div>

  </BaseCard>

</template>

<script setup>

import BaseCard from './BaseCard.vue'
import '../asset/css/TaskCard.css'

defineProps({
  task: {
    type: Object,
    required: true
  }
})

defineEmits(['complete', 'delete'])

</script>


