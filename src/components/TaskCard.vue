<script setup>
import BaseCard from './BaseCard.vue';
import { ref, computed } from 'vue';

const props = defineProps({
    task: {
        type: Object,
        required: true
    },
})

const emit = defineEmits(['delete, complete'])
//Status
const submitState = ref('idle');
const buttonTask = computed(() => {
  if (submitState.value === 'pending') 
  if (submitState.value === 'completed') return 'Completed'
  return 'Submit'
})

//Delete Task
const deleteTask = (id) => {
  if (confirm('Are you sure you want to delete this task?')) {
    tasks.value = tasks.value.filter(task => task.id !== id)
     emit('delete', props.task.id) 
  }
}

//Complete Task
const completeTask = () => {
  submitState.value = 'completed'
  emit('complete', props.task.id)
}

</script>

<template>

<BaseCard>
    <div class="card-content">
        <h3>{{ props.task.title }}</h3>
        <span v-if="props.task.completed !== true" class="pending">Pending</span>
        <span v-else class="completed">Completed</span>
        <button v-if="!props.task.completed" 
                :disabled="submitState === 'completed'
                "@click="completeTask">{{ buttonTask }}</button>
        <button @click="deleteTask" class="delete">Delete</button>
    </div>
</BaseCard>
</template>

<style scoped>
.card-content {
  display: flex;
  padding: 12px;
  margin: 6px;
  align-items: center;
  gap: 20px;
  border: 1px solid black;
}
.card-content button{
    padding: 6px;
}
.card-content .pending{
    background: #9d15155f;
    color: white;
   padding: 2px 6px;
    border-radius:8px;
}
.card-content .completed{
    background: #127c0c5f;
    color: white;
    padding: 2px 6px;
    border-radius:8px;
}
button{
    padding: 12px;
    
}

</style>