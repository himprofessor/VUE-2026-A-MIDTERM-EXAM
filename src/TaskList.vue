<script setup>
import TaskCard from './TaskCard.vue';
const props = defineProps({tasks:Array})
const emit = defineEmits(['complete', 'delete-task'])

</script>
<template>
  <div>
    <div v-if="tasks && tasks.length > 0">
      <div>Found {{ tasks.length }} tasks</div>
      <div class="tasks">
        <TaskCard
          v-for="task in tasks"
          :key="task.id"
          :task="task"
          @complete="emit('complete', task.id)"
          @delete-task="emit('delete-task', task.id)" 
        />
      </div>
    </div>
    <div class="no-task" v-else>
      Enjoy your free tim
    </div>
  </div>
</template>

<style scoped>
.tasks{
  display:flex;
  flex-wrap:wrap;
  gap:2rem;
  margin-top:1rem;
}
</style>


