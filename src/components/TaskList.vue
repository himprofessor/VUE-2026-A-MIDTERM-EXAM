<script setup>
import TaskCard from "./TaskCard.vue";
defineProps({
    tasks: { type: Array, required: true }
})

const emit = defineEmits(['delete', 'complete']);
</script>

<template>
    <div class="task-list">
        <div class="task-card">
            <TaskCard v-for="task in tasks" :key="task.id" :title="task.title" :status="task.status"  @delete="emit('delete', task)" @complete="emit('complete', task)"/>
        </div>
    </div>
</template>