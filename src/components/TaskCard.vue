<script setup>
import BaseCard from "./BaseCard.vue";

const props = defineProps({
  task: { type: Object, required: true },
});

const emit = defineEmits(["delete-task", "complete-task"]);

const deleteTask = () => {
  emit("delete-task", props.task.id);
};
const completeTask = () => {
  emit("complete-task", props.task.id);
};
</script>

<template>
  <BaseCard>
    <h3 :class="{ 'line-through': task.completed }">{{ task.title }}</h3>
    <p class="status-text">
      Status:
      <span :class="task.completed ? 'status-done' : 'status-pending'"
        >{{ task.completed ? "Completed" : "Pending" }}
      </span>
    </p>

    <button v-if="!task.completed" @click="completeTask" class="btn-complete">
      Complete
    </button>
    <button @click="deleteTask" class="btn-delete">Delete</button>
  </BaseCard>
</template>

<style scoped>
button {
  margin-right: 5px;
  padding: 8px 12px;
}
.btn-complete {
  background: green;
  color: white;
  border: none;
}
.btn-delete {
  background: red;
  color: white;
  border: none;
}
</style>
