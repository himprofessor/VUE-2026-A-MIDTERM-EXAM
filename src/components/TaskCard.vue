<script setup>
const props = defineProps({
  task: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['complete', 'delete'])

function handleComplete() {
  emit('complete', props.task.id)
}

function handleDelete() {
  emit('delete', props.task.id)
}
</script>

<template>
  <div class="task-card" :class="{ 'task-completed': task.completed }">
    <div class="task-info">
      <div class="task-check-row">
        <button
          class="check-btn"
          :class="{ checked: task.completed }"
          @click="handleComplete"
          :title="task.completed ? 'Mark as pending' : 'Mark as completed'"
        >
          <svg v-if="task.completed" class="check-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="20 6 9 17 4 12" />
          </svg>
        </button>
        <div class="task-text">
          <h3 class="task-title" :class="{ 'line-through': task.completed }">
            {{ task.title }}
          </h3>
          <span
            class="status-badge"
            :class="task.completed ? 'status-completed' : 'status-pending'"
          >
            <span class="status-dot"></span>
            {{ task.completed ? 'Completed' : 'Pending' }}
          </span>
        </div>
      </div>
    </div>
    <div class="task-actions">
      <button
        class="btn btn-complete"
        :disabled="task.completed"
        @click="handleComplete"
      >
        <svg class="action-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <polyline points="20 6 9 17 4 12" />
        </svg>
        Complete
      </button>
      <button class="btn btn-delete" @click="handleDelete">
        <svg class="action-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <polyline points="3 6 5 6 21 6" />
          <path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2" />
          <line x1="10" y1="11" x2="10" y2="17" />
          <line x1="14" y1="11" x2="14" y2="17" />
        </svg>
        Delete
      </button>
    </div>
  </div>
</template>

<style scoped>
.task-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 12px;
  width: 100%;
}

.task-info {
  flex: 1;
  min-width: 0;
}

.task-check-row {
  display: flex;
  align-items: center;
  gap: 14px;
}

.check-btn {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  border: 2px solid #d1d5db;
  background: transparent;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: all 0.2s ease;
  padding: 0;
}

.check-btn:hover {
  border-color: #6366f1;
  background: rgba(99, 102, 241, 0.05);
}

.check-btn.checked {
  background: #10b981;
  border-color: #10b981;
  color: #fff;
}

.check-btn.checked:hover {
  background: #059669;
  border-color: #059669;
}

.check-icon {
  width: 14px;
  height: 14px;
}

.task-text {
  min-width: 0;
}

.task-title {
  margin: 0 0 4px 0;
  font-size: 1rem;
  font-weight: 600;
  color: #1f2937;
  word-break: break-word;
  transition: all 0.3s ease;
}

.line-through {
  text-decoration: line-through;
  color: #9ca3af;
}

.status-badge {
  font-size: 0.75rem;
  font-weight: 600;
  padding: 3px 10px 3px 8px;
  border-radius: 20px;
  display: inline-flex;
  align-items: center;
  gap: 5px;
  width: fit-content;
}

.status-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  display: inline-block;
}

.status-pending {
  color: #b45309;
  background-color: #fef3c7;
}

.status-pending .status-dot {
  background: #b45309;
}

.status-completed {
  color: #059669;
  background-color: #d1fae5;
}

.status-completed .status-dot {
  background: #059669;
}

.task-actions {
  display: flex;
  gap: 8px;
  flex-shrink: 0;
}

.btn {
  padding: 8px 16px;
  border: none;
  border-radius: 10px;
  font-size: 0.85rem;
  cursor: pointer;
  font-weight: 600;
  font-family: inherit;
  transition: all 0.2s ease;
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.action-icon {
  width: 14px;
  height: 14px;
}

.btn-complete {
  background: #f0fdf4;
  color: #059669;
  border: 1px solid #bbf7d0;
}

.btn-complete:hover:not(:disabled) {
  background: #dcfce7;
  transform: translateY(-1px);
  box-shadow: 0 2px 8px rgba(5, 150, 105, 0.15);
}

.btn-complete:disabled {
  background: #f3f4f6;
  color: #d1d5db;
  border-color: #e5e7eb;
  cursor: not-allowed;
}

.btn-delete {
  background: #fef2f2;
  color: #ef4444;
  border: 1px solid #fecaca;
}

.btn-delete:hover {
  background: #fee2e2;
  transform: translateY(-1px);
  box-shadow: 0 2px 8px rgba(239, 68, 68, 0.15);
}

@media (max-width: 480px) {
  .task-card {
    flex-direction: column;
    align-items: stretch;
  }

  .task-actions {
    justify-content: flex-end;
  }
}
</style>
