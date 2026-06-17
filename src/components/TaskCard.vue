<script setup>
    import BaseCard from "./BaseCard.vue"
        defineProps({
            task:Object
        })
    const emit = defineEmits([
        "complete","delete"
        ])
</script>
<template>
    <BaseCard>
        <h2>{{ task.title }}</h2>

        <span
            class="status"
            :class="task.completed ? 'done' : 'pending'">
            <span class="icon">
            {{ task.completed ? '🟢' : '🟡' }}
            </span>
            {{ task.completed ? 'Done' : 'Pending' }}
        </span>

        <p>
            Status:
            <span v-if="task.completed">Completed</span>
            <span v-else>Pending</span>
        </p>

        <button
            @click="emit('complete',task.id)">Complete
        </button>

        <button
            @click="emit('delete',task.id)">Delete
        </button>
    </BaseCard>
</template>

<style>
    .top{
        display:flex;
        justify-content:space-between;
        align-items:center;
    }
    h3{
        margin:0;
        font-size:18px;
        }
    .done{
        padding:5px 12px;
        border-radius:20px;
        font-size:13px;
        background:#b4edcf;
        color:#046b4b;
    }
    .pending{
        background:#f6e9b4;
        color:#c76d06;
        padding:5px 12px;
        border-radius:20px;
        font-size:13px;
    }
    .actions{
        display:flex;
        justify-content:flex-end;
        gap:10px;
    }
    button{
        padding:8px 18px;
        border:none;
        border-radius:8px;
        cursor:pointer;
        color:white;
    }
    .complete{
        background:#2563eb;
    }
    .delete{
         background:#ef4444;
    }
</style>