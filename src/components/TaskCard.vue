<template>
    <BaseCard>
        <!-- student info -->
        <div class="task-card">
            <div class="info">
                <h3 class="title">{{ task.title }}</h3>
                <span :class="['badge', task.completed ? 'completed' : 'pending']">
                    {{ task.completed ? 'Completed' : 'Pending' }}
                </span>
            </div>
            <div class="actions">
                <button class="btn-secondary" @click="$emit('delete-task', task.id)">Delete</button>
            </div>
        </div>
    </BaseCard>
</template>

<script setup>
import { ref } from 'vue'
import BaseCard from './BaseCard.vue';


const emit = defineEmits(['delete-task']);

const props = defineProps({
  task: {
    type: Object,
    required: true
  }
})
</script>

<style scoped></style>