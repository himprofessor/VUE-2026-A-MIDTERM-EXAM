<template>
  <div>
    <h1>List All Tasks:</h1>
    <div class="task-list">
      <TaskCard 
        v-for="task in tasks" 
        :key="task.id" 
        :task="task" 
        @complete="$emit('complete', task)"
        @delete="$emit('delete', task)"
        @select="$emit('select', task)"
      />
    </div>
  </div>
</template>

<script setup>
import TaskCard from './TaskCard.vue';

const props = defineProps({
  tasks: {type: Array,required: true}
});

defineEmits(['complete', 'delete', 'select']);
</script>

<style scoped>
.task-list{
    display: flex;
}
h1{
    margin: 16px;
}
</style>
