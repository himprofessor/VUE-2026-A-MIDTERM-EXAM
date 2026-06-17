<template>
  <div class="task-list-container">
    <div v-if="tasks.length > 0" class="task-list">
      <TaskCard v-for="task in tasks" :key="task.id" :task="task" @complete-task="handleCompleteTask"
        @delete-task="handleDeleteTask" />
    </div>

    <div v-else class="empty-state">
      <p> 🎉 No tasks left! </p>
      <p> Enjoy your free time. </p>
    </div>

  </div>
</template>


<script>
import TaskCard from './TaskCard.vue'

export default {
  components: {
    TaskCard
  },
  props: {
    tasks: {
      type: Array,
      required: true
    }
  },
  methods: {
    handleCompleteTask(taskId) {
      this.$emit('complete-task', taskId)
    },
    handleDeleteTask(taskId) {
      this.$emit('delete-task', taskId)
    }
  }
}
</script>


<style scoped>
.task-list-container {
  width: 100%;
}

.task-list {
  display: flex;
  flex-direction: column;
}

.empty-state {
  text-align: center;
  padding: 40px 20px;
  color: #999;
  background-color: rgb(212, 224, 207);
  border-radius: 16px;

}

.empty-state p {
  font-size: 18px;
  margin: 10px 0;
}
</style>
