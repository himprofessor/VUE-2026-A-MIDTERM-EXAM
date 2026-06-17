<template>
    <div class="tasks-list">
        <div v-if="tasks.length > 0">
            <TaskCard v-for="task in tasks" 
                :key="task.id" 
                :id="task.id" 
                :title="task.title" 
                :completed="task.completed"
                @complete="$emit('complete', $event)" 
                @delete="$emit('delete', $event)" />
        </div>

        <div v-else class="empty-state">
            <p>🎉 No tasks left! ││ Enjoy your free time.</p>
        </div>
    </div>
</template>

<script setup>
import TaskCard from './TaskCard.vue';
defineProps({
    tasks: Array
})
defineEmits(['complete', 'delete'])
</script>

<style scoped>
.tasks-list {
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 2rem;
}
</style>