<script setup>
    import BaseCard from './BaseCard.vue';
    const props = defineProps({
        task:Object
    });

    const emit = defineEmits (["complete-task]", "delete-task"])

    const completeTask = () =>{
        emit("complete-task", props.task.id)
    }

    const deleteTask = () =>{
        emit("delete-task", props.task.id)
    };

</script>

<template>
    <BaseCard>
        <div class="task-card">
            <h2>{{ task.title}}</h2>
            <p >{{ task.completed }}</p>
        </div>

        <div class="card-button">
            <button @click="completeTask">Complete</button>
            <button @click="deleteTask">Delete</button>
        </div>
    
    </BaseCard>

</template>


<style>
.card-button{
    display: flex;
    justify-content: center;
    gap: 10px;
}

</style>