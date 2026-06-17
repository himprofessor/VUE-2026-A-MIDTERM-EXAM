<script setup>
import { computed } from 'vue'; 
import TaskCard from './TaskCard.vue';

const props = defineProps({ 
    tasks: Array
});

const emit = defineEmits(["complete-task", "delete-task"]);

const totalTasks = computed(() => {
    return props.tasks ? props.tasks.length : 0;
});
</script>

<template>
    <div class="text">
        <div >
        <p>You have task {{ totalTasks }} today.</p>
    </div>

    <div v-if="tasks && tasks.length > 0" class="task-list">
        <TaskCard
            v-for="task in tasks"
            :key="task.id"
            :task="task"
            @complete-task="emit('complete-task', $event)"
            @delete-task="emit('delete-task',$event)"
        >
        </TaskCard>
    </div>

    <div v-else class="free">
        <p>No task Left!</p>
        <p>Enjoy your free time</p>
    </div>
    </div>
</template>

<style>
.free{
    padding: 20px;
    color: #060505;
    border: 1px solid black;
    width: 30%;
    border-radius: 20px;
}
.text{
    text-align: center;;
}
</style>
