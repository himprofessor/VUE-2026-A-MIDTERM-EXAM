<script setup>
import TaskCard from "./TaskCard.vue";
defineProps({
    tasks: { type: Array, required: true }
})
</script>

<template>
    <div class="task-list">
        <div class="task-card">
            <TaskCard v-for="task in tasks" :key="task.id" :title="task.title" :status="task.status" />
        </div>
    </div>
</template>