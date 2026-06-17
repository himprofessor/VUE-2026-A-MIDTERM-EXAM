<template>
    <BaseCard>
        <!-- student info -->
        <div class="task-card">
            <div class="info">
                <span class="title">{{ task.title }}</span>
                <span :class="['badge', task.completed ? 'completed' : 'pending']">
                    {{ task.completed ? 'Completed' : 'Pending' }}
                </span>
            </div>
            <div class="actions">
                <button :class="task.completed ? 'btn-undo' : 'btn-complete'" @click="$emit('toggle-status', task.id)">
                    {{ task.completed ? 'Undo' : 'Complete' }}
                </button>

                <button class="btn-delete" @click="$emit('delete-task', task.id)">
                    Delete
                </button>
            </div>
        </div>
    </BaseCard>
</template>

<script setup>
import { ref } from 'vue'
import BaseCard from './BaseCard.vue';

// emit events
const emit = defineEmits(['delete-task', 'toggle-status']);

const props = defineProps({
    task: {
        type: Object,
        required: true
    }
})
</script>


<style scoped>
.task-card {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
.task-info {
    display: flex;
    flex-direction: column;
    gap: 6px;
}

.task-title {
    font-size: 1.05rem;
    font-weight: 600;
    color: #212529;
}

.task-title.completed {
    text-decoration: line-through;
    color: #adb5bd;
}
.task-actions {
    display: flex;
    align-items: center;
    gap: 8px;
}
button {
    padding: 6px 14px;
    border-radius: 6px;
    font-size: 0.85rem;
    font-weight: 600;
    border: none;
    cursor: pointer;
    transition: background-color 0.2s ease;
}

.btn-complete {
    background-color: #228be6;
    color: white;
}
.btn-complete:hover {
    background-color: #1c7ed6;
}

.btn-undo {
    background-color: #f1f3f5;
    color: #495057;
}
.btn-undo:hover {
    background-color: #e9ecef;
}

.btn-delete {
    background-color: #fff5f5;
    color: #fa5252;
    border: 1px solid #ffe3e3;
}
.btn-delete:hover {
    background-color: #ffe3e3;
}

.badge {
    padding: 3px 10px;
    border-radius: 4px;
    font-size: 0.75rem;
    font-weight: 700;
    width: max-content;
    text-transform: uppercase;
    letter-spacing: 0.3px;
}

.badge.pending {
    background-color: #fff9db;
    color: #f59f00;
    border: 1px solid #fff3bf;
}

.badge.completed {
    background-color: #ebfbee;
    color: #40c057;
    border: 1px solid #d3f9d8;
}

</style>