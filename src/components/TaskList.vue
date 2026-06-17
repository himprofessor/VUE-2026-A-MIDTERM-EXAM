<template>
    <div class="task-list">
        <TaskCard v-for="task in tasks" :key="task.id" :task="task" @delete-task="$emit('delete-task', $event)"
            @toggle-status="$emit('toggle-status', $event)" />
        <p v-if="tasks.length === 0" class="empty">No tasks found.</p>

    </div>
</template>

<script setup>

import TaskCard from './TaskCard.vue';
defineProps({
    tasks: {
        type: Array,
        required: true
    }
});
defineEmits(['delete-task', 'toggle-status']);
</script>
delete