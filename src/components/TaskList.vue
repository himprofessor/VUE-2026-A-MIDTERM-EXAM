<template>
  <div>
    <div v-if="tasks.length > 0" class="task-grid">
      <TaskCard
        v-for="task in tasks"
        :key="task.id"
        :task="task"
        @complete-task="$emit('complete-task', task.id)"
        @delete-task="$emit('delete-task', task.id)"
      />
    </div>
    <div v-else class="empty">
       No tasks left! <br />
      Enjoy your free time.
    </div>
  </div>
</template>

<script>
import TaskCard from './TaskCard.vue';

export default {
  name: 'TaskList',
  props: {
    tasks: {
      type: Array,
      required: true
    }
  },
  components: { TaskCard }
};
</script>

<style>
.task-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr); 
  gap: 16px;                             
  max-width: 900px;                      
  margin: 0 auto;                       
}

.empty {
  text-align: center;
  font-size: 1.1rem;
  color: #555;
  margin-top: 20px;
}
</style>
