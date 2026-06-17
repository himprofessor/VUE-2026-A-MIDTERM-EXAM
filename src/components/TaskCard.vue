<script setup>
defineProps({
  task: {
    type: Object,
    required: true
  }
})

// defineEmits for communicate from child to parent using Emit
const emit = defineEmits(['complete', 'delete'])

function onComplete() {
  emit('complete')
}

function onDelete() {
  emit('delete')
}
</script>

<template>
  <div class="task-card">
    
    <div class="task-title">{{ task.title }}</div>

    <div class="task-meta">

      <span class="badge" :class="task.completed ? 'badge--completed' : 'badge--pending'">
        Status: {{ task.completed ? 'Completed' : 'Pending' }}
      </span>

    </div>

    <div class="task-actions">
      <button class="button button-complete" @click="onComplete" type="button">
        {{ task.completed ? 'Undo Complete' : 'Complete' }}
      </button>
      <button class="button button-delete" @click="onDelete" type="button">
        Delete
      </button>
    </div>
  </div>
</template>

<style scoped>
.task-card {
  display: flex;
  justify-content: space-around;
  align-items: center;
}

.task-title {
  font-size: 16px;
  font-weight: 600;
  color: #0f172a;
  display: flex;
  align-items: center;
  justify-content: start;

}
.task-meta {
  display: flex;
  gap: 8px;
  align-items: center;
}

.badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 4px 10px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

.badge::before {
  content: '';
  display: inline-block;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: currentColor;
}

.badge--pending {
  color: #b45309;
  background: #fef3c7;
}

.badge--completed {
  color: #15803d;
  background: #dcfce7;
}

.task-actions {
  margin-top: 4px;
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.button {
  border: none;
  padding: 8px 12px;
  border-radius: 8px;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  color: white;
}

.button-complete {
  background: #0ea5e9;
}

.button-complete:hover {
  background: #0284c7;
}

.button-delete {
  background: #ef4444;
}

.button-delete:hover {
  background: #dc2626;
}
</style>
