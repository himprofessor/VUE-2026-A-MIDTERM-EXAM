<template>
    <div class="task-list">
        <div v-for="task in tasks" :key="task.id" class="task-item">
            <span :class="{ completed: task.completed }">
                {{ task.title }}
            </span>
            <button @click="$emit('delete-task', task.id)">Delete</button>
        </div>
        <p v-if="tasks.length === 0" class="empty">No tasks found.</p>

    </div>
</template>

<script setup>
defineProps({
    tasks: {
        type: Array,
        required: true
    }
});
defineEmits(['delete-task']);
</script>
