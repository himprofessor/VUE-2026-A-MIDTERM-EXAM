<template>
<div class="task-list-wrapper">
    <div v-if="tasks.length > 0" class="list-container">
    <TaskCard 
        v-for="item in tasks" 
        :key="item.id" 
        :task="item"
        @complete-task="$emit('bubble-complete', $event)"
        @delete-task="$emit('bubble-delete', $event)"
    />
    </div>

    <div v-else class="empty-state-card">
    <h3> 🎉No tasks task left!</h3>
    <p>Enjoy your free time.</p>
    </div>
</div>
</template>

<script setup>
import TaskCard from './TaskCard.vue';

defineProps({
tasks: 
{
    type: Array,
    required: true
}
});

defineEmits(['bubble-complete', 'bubble-delete']);
</script>

<style scoped>
.task-list-container 
{
    max-width: 600px; 
    margin: 40px auto;
    padding: 0 20px;
    font-family: 'Inter', sans-serif; 
}

h1 {
    color: #240370;
    margin-bottom: 5px;
}
</style>
