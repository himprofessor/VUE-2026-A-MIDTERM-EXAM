<template>
<BaseCard>
    <div class="card-content">
    <div class="title-row">
        <h3>{{ task.title }}</h3>
        <span v-if="task.completed" class="done-indicator">✅Done</span>
    </div>

    <!-- Feature 4: Status Badge -->
    <p class="status-line">
        Status: 
        <span :class="['status-badge', task.completed ? 'completed' : 'pending']">
        ● {{ task.completed ? 'Completed' : 'Pending' }}
        </span>
    </p>

    <!-- Action Elements -->
    <div class="action-buttons">
        <button class="btn btn-complete" @click="$emit('complete-task', task.id)":disabled="task.completed">Complete </button>     
        <button class="btn btn-delete" @click="$emit('delete-task', task.id)">Delete</button>
    </div>
    </div>
  </BaseCard>
</template>

<script setup>
import BaseCard from './BaseCard.vue';

// Feature 1 & 7: Receive item payload
defineProps({
    task: {
        type: Object,
        required: true
    }
});

// Feature 7: Event registration
defineEmits(['complete-task', 'delete-task']);
</script>

<style scoped>
.task-card 
{
    border-radius: 8px;      
    padding: 20px;
    margin-bottom: 15px;
    background-color: #a51717;
    box-shadow: 0 2px 4px rgba(40, 5, 73, 0.05);
}
.actions {
    display: flex;
    gap: 10px;
    margin-top: 15px;
}
.btn {
    flex: 2;
    padding: 10px;
    border-color: #100b4d ;
    border-radius: 5px;
    cursor: pointer;
}
.complete-btn
{ 
    background-color: #4caf50; 
    color: rgb(138, 170, 189); 
}
.delete-btn 
{ 
    background-color: #f44336; 
    color: rgb(138, 170, 189); 
}
.btn:hover 
{ 
    opacity: 0.8; 
}
.completed 
{
    color: #4caf50; 
}
.pending 
{ 
    color: #062870; 
}
</style>
