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

<style scoped></style>