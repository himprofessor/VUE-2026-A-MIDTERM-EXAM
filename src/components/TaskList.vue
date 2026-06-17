<script setup>
import BaseCard from './BaseCard.vue';
import TaskCard from './TaskCard.vue';

defineProps({
  tasks: Array
})

defineEmits(['toggle-complete', 'delete-task'])
</script>

<template>
    <BaseCard>
  <div class="task-list">
    <h3>My Tasks</h3>
   <p class="task-count">I have {{ tasks.length }} {{ tasks.length === 1 ? 'task' : 'tasks' }} today</p>
   <div v-if="tasks.length > 0"> 
   <TaskCard
      v-for="task in tasks"
      :key="task.id"
      :task="task"
      @toggle-complete="$emit('toggle-complete', $event)"
      @delete-task="$emit('delete-task', $event)"
    />
    
    </div>
    <div v-else class="empty-state">
      No tasks left! <br />
      Enjoy your free time.
    </div>
  </div>
  </BaseCard>
</template>

<style>
body{
    width: 50%;
}
.task-list h3{
    text-align: center;
    background: teal;
    color: white;
    border-radius: 8px;
    padding: 12px;
}
.task-list p{
     text-align: center;
}
.empty-state{
    background: teal;
    color: white;
    border-radius: 12px;
    width: 50%;
    padding: 24px;
    align-self: center;
}
</style>


