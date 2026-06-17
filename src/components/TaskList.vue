<template>
    <div class="task-list">
        <div v-for="task in tasks" :key="task.id" class="task-item">
            <div class="task-info">
                <span :class="{ completed: task.completed }" class="task-title">
                    {{ task.title }}
                </span>
                <!-- Status Badge -->
                <span :class="['badge', task.completed ? 'completed' : 'pending']">
                    {{ task.completed ? 'Completed' : 'Pending' }}
                </span>
            </div>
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
