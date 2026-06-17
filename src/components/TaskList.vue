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
            <div class="task-actions">
                <button :class="task.completed ? 'btn-undo' : 'btn-complete'" @click="$emit('toggle-status', task.id)">
                    {{ task.completed ? 'Undo' : 'Complete' }}
                </button>
                <button @click="$emit('delete-task', task.id)">Delete</button>
            </div>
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
defineEmits(['delete-task', 'toggle-status']);
</script>
delete