<template>
  <BaseCard @click="$emit('select')">
    <div class="task-card">
      <h3>{{ task.title }}</h3>
      <p>Status: 
        <span v-if="task.completed" class="status-badge">Completed</span>
        <span v-else class="status-badge">Pending</span>
      </p>

      <button v-bind="completed" style="background: green; border: none; padding: 6px; border-radius: 4px; color: aliceblue; cursor: pointer;  " @click.stop="$emit('complete')">Complete</button>
      <button v-bind="delete" style="background: red; border: none; padding: 6px; color: aliceblue; border-radius: 4px; cursor: pointer; " @click.stop="$emit('delete')">Delete</button>
    </div>
  </BaseCard>
</template>

<script setup>
import BaseCard from './BaseCard.vue';

const props = defineProps({task: {type: Object,required: true}
});

defineEmits(['complete', 'delete', 'select']);
</script>

<style scoped>
.task-card {
  cursor: pointer;
}
button{
  margin: 4px 8px;
}
/* button .delete{
  background: red;
} */
</style>

