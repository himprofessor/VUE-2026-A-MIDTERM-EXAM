<template>
  <div class="task-list">
    <div v-if="tasks.length === 0" class="empty-state">
      <p class="empty-icon">🎉</p>
      <h3 class="empty-title">No tasks left!</h3>
      <p class="empty-subtitle">Enjoy your free time.</p>
    </div>
    <div v-else>
      <TaskCard 
        v-for="item in tasks" 
        :key="item.id" 
        :task="item"
        @toggle-complete="$emit('modify-status', $event)"
        @delete-task="$emit('remove-item', $event)"
      />
    </div>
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
defineEmits(['modify-status', 'remove-item']);
</script>

<style scoped>
.empty-state {
  text-align: center;
  padding: 40px 20px;
  border: 2px dashed #cbd5e1;
  border-radius: 12px;
  background-color: #f8fafc;
}

.empty-icon {
  font-size: 40px;
  margin: 0 0 12px 0;
}

.empty-title {
  margin: 0 0 4px 0;
  color: #1e293b;
  font-size: 20px;
}

.empty-subtitle {
  margin: 0;
  color: #64748b;
  font-size: 14px;
}
</style>
