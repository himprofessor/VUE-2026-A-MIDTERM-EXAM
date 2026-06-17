<template>
  <BaseCard>
    <div class="task-card">
      <div class="task-title">{{ task.title }}</div>

      <div class="task-status">
        Status:
        <span :class="['status-badge', task.completed ? 'completed' : 'pending']">
          {{ task.completed ? 'Completed' : 'Pending' }}
        </span>
      </div>

      <div class="task-buttons">
        <button @click="handleComplete" class="btn btn-complete">
          {{ task.completed ? 'Reopen' : 'Complete' }}
        </button>
        <button @click="handleDelete" class="btn btn-delete">
          Delete
        </button>
      </div>
    </div>
  </BaseCard>
</template>


<script>
import BaseCard from './BaseCard.vue'

export default {
  components: {
    BaseCard
  },
  props: {
    task: {
      type: Object,
      required: true
    }
  },
  methods: {
    handleComplete() {
      this.$emit('complete-task', this.task.id)
    },
    handleDelete() {
      this.$emit('delete-task', this.task.id)
    }
  }
}
</script>



<style scoped>
.task-card {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.task-title {
  font-size: 18px;
  font-weight: bold;
  color: #333;
}

.task-status {
  font-size: 14px;
  color: #666;
}

.status-badge {
  padding: 4px 8px;
  border-radius: 4px;
  font-weight: bold;
  margin-left: 5px;
}

.status-badge.pending {
  background-color: #fff3cd;
  color: #856404;
}

.status-badge.completed {
  background-color: #cae2d0;
  color: #155724;
}

.task-buttons {
  display: flex;
  gap: 10px;
  margin-top: 10px;
}

.btn {
  padding: 8px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  font-weight: bold;
}

.btn-complete {
  background-color: #1ad947;
  color: white;
}

.btn-complete:hover {
  background-color: #1b712e;
}

.btn-delete {
  background-color: #e14454;
  color: white;
}

.btn-delete:hover {
  background-color: #b82d39;
}
</style>
