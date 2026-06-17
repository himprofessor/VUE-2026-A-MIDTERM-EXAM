<template>
  <div class="task-list">
    <TaskCard
      v-for="task in tasks"
      :key="task.id"
      :task="task"
      v-if="tasks.length > 0"
      @delete="deleteTask"
      :isDone="task.completed"
      @complete="completeTask"
    />

    <div v-else class="empty-task">
      <p>🎉 No tasks left!</p>
      <p>Enjoy your free time.</p>
    </div>

  </div>
</template>

<script setup>
import TaskCard from "./TaskCard.vue";

const props = defineProps({
  tasks: Array,

});

const emit = defineEmits(["delete", "complete"]);

function deleteTask(id) {
  // console.log(id);
  emit("delete", id);
}

function completeTask(id) {
  // console.log(id);
  emit("complete", id);
}
</script>

<style scoped>
.task-list {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  margin: 0 50px;
}
.empty-task {
  background-color: rgb(235, 228, 228);
  border: 1px solid rgb(218, 215, 215);
  text-align: center;
  width: 550px;
  border-radius: 8px;
  font-weight: 400;
  font-size: 16px;
  margin: 0 auto;
}
</style>
