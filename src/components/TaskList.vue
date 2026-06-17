<script setup>
import BaseCard from './BaseCard.vue'
import TaskCard from './TaskCard.vue'

defineProps({
  tasks: {
    type: Array,
    required: true
  }
})

defineEmits(['complete', 'delete'])

</script>

<template>
  <div class="task-list">
    <BaseCard v-for="task in tasks" :key="task.id">
      <TaskCard
        :task="task"
        @complete="$emit('complete', task.id)"
        @delete="$emit('delete', task.id)"
      />
    </BaseCard>

    <div v-if="tasks.length === 0" class="empty-state">
      🎉 No tasks left!
      <span>Enjoy your free time.</span>
    </div>
  </div>
</template>

<style scoped>

.task-list {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.empty-state {
  text-align: center;
  padding: 48px 16px;
  color: #475569;
  font-size: 18px;
  font-weight: 600;
  background: #f8fafc;
  border: 2px dashed #e2e8f0;
  border-radius: 12px;
}

.empty-state span {
  display: block;
  margin-top: 6px;
  font-size: 14px;
  font-weight: 400;
  color: #64748b;
}
</style>
