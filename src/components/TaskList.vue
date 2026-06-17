<script setup>
import { ref, watch } from 'vue'
import TaskCard from './TaskCard.vue'
import BaseCard from './BaseCard.vue'

const props = defineProps({
  tasks: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['complete', 'delete'])

const taskListRef = ref(null)

function onComplete(taskId) {
  emit('complete', taskId)
}

function onDelete(taskId) {
  emit('delete', taskId)
}
</script>

<template>
  <div class="task-list" ref="taskListRef">
    <TransitionGroup name="list" tag="div" class="task-group">
      <BaseCard
        v-for="task in tasks"
        :key="task.id"
        :completed="task.completed"
      >
        <TaskCard
          :task="task"
          @complete="onComplete"
          @delete="onDelete"
        />
      </BaseCard>
    </TransitionGroup>

    <Transition name="fade">
      <div v-if="tasks.length === 0" class="empty-state">
        <div class="empty-icon-wrap">
          <svg class="empty-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <path d="M9 11l3 3L22 4" />
            <path d="M21 12v7a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11" />
          </svg>
        </div>
        <p class="empty-title">All done! 🎉</p>
        <p class="empty-subtitle">No tasks left. Add a new task above.</p>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
.task-list {
  min-height: 120px;
}

.task-group {
  position: relative;
}

/* TransitionGroup animations */
.list-enter-active {
  transition: all 0.4s ease;
}

.list-leave-active {
  transition: all 0.3s ease;
}

.list-enter-from {
  opacity: 0;
  transform: translateY(-20px) scale(0.95);
}

.list-leave-to {
  opacity: 0;
  transform: translateX(40px) scale(0.95);
}

.list-move {
  transition: transform 0.4s ease;
}

/* Empty state */
.empty-state {
  text-align: center;
  padding: 60px 20px 40px;
  background: rgba(255, 255, 255, 0.6);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  border: 2px dashed rgba(255, 255, 255, 0.4);
}

.empty-icon-wrap {
  width: 72px;
  height: 72px;
  border-radius: 50%;
  background: linear-gradient(135deg, #d1fae5 0%, #a7f3d0 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 20px;
}

.empty-icon {
  width: 36px;
  height: 36px;
  color: #10b981;
}

.empty-title {
  font-size: 1.3rem;
  font-weight: 700;
  color: #374151;
  margin: 0 0 6px 0;
}

.empty-subtitle {
  font-size: 0.95rem;
  color: #6b7280;
  margin: 0;
}

/* Fade transition */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

@media (max-width: 480px) {
  .empty-state {
    padding: 40px 16px 30px;
  }
}
</style>
