<script setup>
import BaseCard from "./BaseCard.vue";

defineProps({
    task: {
        type: Object,
        required: true,
    },
});

const emit = defineEmits([
    "complete-task",
    "delete-task",
]);
</script>
<template>
    <BaseCard>
        <h3>{{ task.title }}</h3>

        <p>
            Status:
            <span class="badge" :class="task.completed ? 'completed' : 'pending'"> {{ task.completed ? "Completed" : "Pending" }} </span>
        </p>

        <div class="buttons">
            <button class="complete-btn" @click="emit('complete-task', task.id)"><b>Complete</b></button>
            <button class="delete-btn" @click="emit('delete-task', task.id)"><b>Delete</b></button>   
        </div>
    </BaseCard>
</template>

<style scoped>
h3 {
    margin-top: 0;
}

.badge {
    padding: 2px 16px;
    border-radius: 16px;
    color: white;
    font-size: 14px;
}

.completed {
    background-color: rgb(4, 69, 4);
}

.pending {
    background-color: rgb(174, 124, 30);
}

.buttons {
    margin-top: 15px;
}

button {
    border: none;
    padding: 8px 16px;
    border-radius: 6px;
    cursor: pointer;
    margin-right: 10px;
}

.complete-btn {
    background-color: #0f7413;
    color: white;
}

.delete-btn {
    background-color: #771710;
    color: white;
}
</style>