<script setup>
import TaskCard from './TaskCard.vue';

const props = defineProps({
    tasks:{
        type:Array,
        required:true
    }
})
const emit = defineEmits([
    'complete-task',
    'delete-task'
])
const completeTask= (id) =>{
    emit('complete-task',id)
}
const deleteTask= (id) =>{
    emit('delete-task',id)
}
</script>

<template>
  <div>
    <div v-if="tasks.length > 0">
      <TaskCard
        v-for="task in tasks"
        :key="task.id"
        :task="task"
        @complete-task="completeTask"
        @delete-task="deleteTask"
      />
    </div>

    <div v-else class="empty">
      <h2>🎉 No tasks left!</h2>
      <p>Enjoy your free time.</p>
    </div>
  </div>
</template>

<style scoped>
.empty{
  background: white;
  padding: 50px;
  text-align: center;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.empty h2 {
  margin-bottom: 10px;
}

.empty p {
  color: #666;
}
</style>