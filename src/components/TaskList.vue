<template>
    <div class="task-list">
        <TaskCard v-for="task in tasks" :key="task.id" :task="task" @delete-task="$emit('delete-task', $event)"
            @toggle-status="$emit('toggle-status', $event)" />
        <p v-if="tasks.length === 0" class="empty">No tasks left! Enjoy your free time.</p>

    </div>
</template>

<script setup>

import TaskCard from './TaskCard.vue';
defineProps({
    tasks: {
        type: Array,
        required: true
    }
});
defineEmits(['delete-task', 'toggle-status']);
</script>

<style scoped>
.task-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-top: 8px;
}

.empty {
  color: #adb5bd;
  font-style: italic;
  text-align: center;
  padding: 32px 0;
  font-size: 0.95rem;
  font-weight: 500;
}
</style>