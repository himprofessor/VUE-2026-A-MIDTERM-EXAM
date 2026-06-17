<template>
  <BaseCard>
    <div class="task-card">
      <h3>{{ task.title }}</h3>
      <p class="status">
        Status:
        <span :class="task.completed ? 'completed' : 'pending'">
          ● {{ task.completed ? 'Completed' : 'Pending' }}
        </span>
      </p>
      <div class="actions">
        <button class="complete" @click="$emit('complete-task', task.id)">Complete</button>
        <button class="delete" @click="$emit('delete-task', task.id)">Delete</button>
      </div>
    </div>
  </BaseCard>
</template>

<script>
import BaseCard from './BaseCard.vue';

export default {
  name: 'TaskCard',
  props: {
    task: {
      type: Object,
      required: true
    }
  },
  components: { BaseCard }
};
</script>

<style>
.task-card {
  display: flex;
  flex-direction: column;
  gap: 3px;
}

h3 {
  margin: 0;
  font-size: 1.2rem;
  color: #2c3e50;
}

.status {
  font-size: 0.95rem;
  color: #555;
}

.completed {
  color: #2e7d32; /* green */
  font-weight: 600;
}

.pending {
  color: #c62828; /* red */
  font-weight: 600;
}

.actions {
  display: flex;
  gap: 10px;
}

button {
  flex: 1;
  padding: 8px 12px;
  border: none;
  border-radius: 6px;
  font-size: 0.9rem;
  cursor: pointer;
  transition: background 0.2s ease, transform 0.1s ease;
}

button.complete {
  background-color: #4caf50;
  color: #fff;
}

button.complete:hover {
  background-color: #388e3c;
  transform: scale(1.03);
}

button.delete {
  background-color: #f44336;
  color: #fff;
}

button.delete:hover {
  background-color: #d32f2f;
  transform: scale(1.03);
}
</style>
