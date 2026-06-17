<template>
    <BaseCard>
        <div class="taks-info">
            <div class="title">
                <h3>{{ title }}</h3>
                <h4 v-if="completed === true">✅ Done</h4>
            </div>
            <div class="status">
                <h4>Status: {{ completed ? 'Completed' : 'Pending' }}</h4>
            </div>
            <div class="actions">
                <button class="btn-complete" @click="$emit('complete', { id, title, completed })">
                    Complete
                </button>
                <button class="btn-delete" @click="$emit('delete', id)">
                    Delete
                </button>
            </div>
        </div>
    </BaseCard>
</template>

<script setup>
import BaseCard from "./BaseCard.vue"
const tasks = defineProps({
    id: Number,
    title: String,
    completed: Boolean
})
defineEmits(['complete', 'delete'])
</script>

<style scoped>
.tasks-info {
    display: flex;
    align-items: center;
    gap: 1rem;
}

.title {
    display: flex;
    justify-content: space-between;
    flex-direction: row;
}

.status {
    margin: 0 0 0.2rem;
    font-size: 1rem;
    font-weight: 600;
    color: #1a202c;
}


.actions {
    display: flex;
    justify-content: flex-end;
    gap: 0.4rem;
}

.btn-complete {
    padding: 0.4rem 0.9rem;
    background: #4f46e5;
    color: white;
    border: none;
    border-radius: 6px;
    font-size: 0.8rem;
    cursor: pointer;
    transition: background 0.2s;
}

.btn-complete:hover {
    background: #4338ca;
}

.btn-delete {
    padding: 0.4rem 0.9rem;
    background: #fff;
    color: #e53e3e;
    border: 1.5px solid #e53e3e;
    border-radius: 6px;
    font-size: 0.8rem;
    cursor: pointer;
    transition: background 0.2s, color 0.2s;
}

.btn-delete:hover {
    background: #e53e3e;
    color: white;
}
</style>