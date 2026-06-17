<template>
  <BaseCard>
    <h2>{{ task.title }}</h2>
    <!-- <p>Status: {{ task.completed }}</p> -->
    <p v-if="task.completed">Status: Completed</p>
    <p v-else>Status: Pending</p>

    <div style="padding-bottom:8px; color: green; font-weight: bold; font-size: 16px;">
        <span v-if="isDone">Done</span>
    </div>

    <div class="btn">
      <button class="btn-completed" @click="handleCompleteTask">Complete</button>
      <button @click="handleDeleteTask">Delete</button>
    </div>

  </BaseCard>
</template>

<script setup>
import BaseCard from "./BaseCard.vue";

const props = defineProps({
  task: Object,
  isDone: Boolean
});

const emit = defineEmits(["delete", "complete"]);

function handleDeleteTask() {
  emit("delete", props.task.id);
}

function handleCompleteTask() {
  emit("complete", props.task.id);
}
</script>

<style scoped>
    .btn {
        display: flex;
        gap: 8px;
    }
    button {
        padding: 6px 12px;
        background-color: rgb(163, 70, 70);
        border: none;
        color: white;
        font-size: 12px;
        font-weight: bold;
        border-radius: 16px;
        cursor: pointer;
    }
    .btn-completed {
        background-color: green;
    }
</style>
