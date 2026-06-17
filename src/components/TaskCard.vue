<script setup>
    defineProps({
    task: {
        type: Object,
        required: true,
    }
})

defineEmits([
    'toggle', 
    'delete',
])
</script>

<template>
    <div class="task-card-layout">
        <div class="row header-row">
            <span class="task-name">{{ task.title }}</span>
            <span v-if="task.completed">Done</span>
        </div>

        <div class="row status-row">
            <span>Status: </span>
            <span :class="['status-badge', task.completed ? 'status-done' : 'status-pending']">
                {{ task.completed ? 'Completed' : 'Pending' }}
            </span>
        </div>

        <div class="row actions-row">
        <button class="btn btn-complete" @click="$emit('toggle')">
            Complete
        </button>
        <button class="btn btn-delete" @click="$emit('delete')">
            Delete
        </button>
        </div>
    </div>
</template>

<style scoped>
.task-card-layout {
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.row { 
    display: flex; 
    align-items: center; 
}
.header-row { 
    justify-content: space-between; 
    font-weight: bold; 
}
.status-row { 
    font-size: 0.9rem; 
    color: #1d1b22; 
}
.actions-row { 
    justify-content: flex-end; 
    gap: 8px; 
    margin-top: 4px; 
}

.status-badge { 
    font-weight: bold; 
    margin-left: 4px; 
}
.status-pending { 
    color: #d32f2f; 
}
.status-done { 
    color: #388e3c; 
}

.btn {  
  border: none;
  font-family: inherit;
  font-size: 0.80rem;
  padding: 4px 8px;
}
.btn-complete { 
    color: #f9f3f3; 
    background-color: #1976d2;
}
.btn-complete:hover { 
    text-decoration: underline; 
}
.btn-delete { 
    color: #f9f3f3; 
    background-color: #c62828;
}
.btn-delete:hover { 
    text-decoration: underline; 
}

</style>
