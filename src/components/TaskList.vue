<script setup>
import BaseCard from './BaseCard.vue'
import TaskCard from './TaskCard.vue'

defineProps({
  tasks: {
    type: Array,
    required: true
  }
})

defineEmits([
    'toggle-task', 
    'delete-task',
])
</script>

<template>
  <div class="tasks-board">
    <header class="board-header">
        <h2>My Tasks</h2>
        <p v-if="tasks.length > 0">You have {{ tasks.length }} tasks today</p>
    </header>


    <div class="board-body">
        <template v-if="tasks.length > 0">
            <BaseCard v-for="task in tasks" :key="task.id">
            <TaskCard 
                :task="task" 
                @toggle="$emit('toggle-task', task.id)"
                @delete="$emit('delete-task', task.id)"
            />
            </BaseCard>
        </template>

        <div v-else class="empty-state">
            <p class="emojy">congratuation!</p>
            <h3>No tasks left!</h3>
            <p class=" ">Enjoy your free time.</p>
        </div>
    </div>
  </div>
</template>

<style scoped>
.tasks-board{
    border: none;
    border-radius: 8px;
    background: rgb(71, 89, 176);
    overflow: hidden;
    color: rgb(239, 242, 245);
}
.board-header {
    padding: 16px;
}
.board-header h2 { 
    margin: 0; 
    font-size: 1.4rem; 
}
.board-header p { 
    margin: 4px 0 0 0; 
    color: #d3dcd6; 
    font-size: 0.9rem; 
}
.board-body { 
    padding: 16px; 
}


/* .empty-state {
  text-align: center;

} */


</style>

