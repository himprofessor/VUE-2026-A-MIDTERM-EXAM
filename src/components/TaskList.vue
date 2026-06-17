<script setup>

    import TaskCard from "./TaskCard.vue"
    defineProps({
        tasks:Array
    })
    defineEmits([
        "complete","delete"
    ])
</script>
<template>
    <div>
        <h3>You have {{ tasks.length }} tasks</h3>
        <div v-if="tasks.length">
            <TaskCard
                v-for="task in tasks":key="task.id":task="task"
                @complete="$emit('complete',$event)"
                @delete="$emit('delete',$event)"
            />
        </div>
        <div v-else>
            <h2>No tasks left!</h2>
            <p>Enjoy your free time</p>
        </div>
    </div>
</template>

<style>
    .list{
        padding:25px;
    }
    .empty{
        height:250px;
        display:flex;
        flex-direction:column;
        justify-content:center;
        align-items:center;
        color:#777;
    }
</style>