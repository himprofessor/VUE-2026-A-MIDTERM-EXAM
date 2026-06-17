<template>

  <div class="task-list">
    <div v-if="tasks.length === 0" class="state">
      <div class="icon">🎉</div>
      <p class="title">No tasks left!</p>
      <p class="sub">Enjoy your free time with No tasts.</p>
    </div>

    <div v-else class="task-items">
      <TaskCard
        v-for="task in tasks"
        :key="task.id"
        :task="task"
        @complete="$emit('complete', $event)"
        @delete="$emit('delete', $event)"
      />
    </div>
  </div>

</template>

<script setup>

import TaskCard from './TaskCard.vue'
import '../asset/css/TaskList.css'

defineProps({
  tasks: {
    type: Array,
    required: true
  }
})

defineEmits(['complete', 'delete'])

</script>

