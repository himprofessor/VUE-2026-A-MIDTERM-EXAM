<template>
  <BaseCard>
    <div class="task-card">
      <div class="task-top">
        <span class="task-title">{{ task.title }}</span>
        <span v-if="task.completed" class="mark">Done</span>
      </div>

      <div class="task-status">
        Status:
        <span :class="task.completed ? 'status-completed' : 'status-pending'">
          {{ task.completed ? "Completed" : "Pending" }}
        </span>
      </div>

      <div class="task-buttons">
        <button class="btn btn-complete" @click="handleComplete" :disabled="task.completed">
          Complete
        </button>

        <button class="btn btn-delete" @click="handleDelete">
          Delete
        </button>
      </div>
    </div>
  </BaseCard>
</template>

<script>
import BaseCard from "./BaseCard.vue";

export default {
    name: 'TaskCard',
    
    components: {
        BaseCard
    },

    props: {
        task: {
            type: Object,
            required: true
        }
    },

    emits: [
      'complete-task',
      'delete-task'
    ],

    methods: {
        handleComplete() {
            this.$emit('complete-task',
            this.task.id)
        },
        handleDelete() {
            this.$emit('delete-task',
            this.task.id)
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

.task-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.task-title {
  font-size: 16px;
  font-weight: bold;
}

.mark {
  font-size: 12px;
  border-radius: 12px;
}

.task-status {
  font-size: 13px;
  color: #555;
}

.status-pending {
  color: #e67e22;
}

.status-completed {
  color: #008f15;
}

.task-buttons {
  display: flex;
  gap: 8px;
  justify-content: flex-end;
}

.btn {
  padding: 6px 14px;
  border: none;
  border-radius: 4px;
  font-size: 12px;
}

.btn-complete {
  background-color: #006eb7;
  color: white;
}

.btn-complete:disabled {
  background-color: #aaa;
}

.btn-delete {
  background-color: #d41500;
  color: white;
}
</style>
