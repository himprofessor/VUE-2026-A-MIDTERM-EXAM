<template>
    <div class="task-list">
        <div v-if="tasks.length === 0" class="empty-state">
            <p>No tasks left!</p>
            <p>Enjoy your free time.</p>
        </div>

        <TaskCard
        v-for="task in tasks"
        :key="task.id"
        :task="task"
        @complete-task = "$emit('complete-task', $event)"
        @delete-task="$emit('delete-task', $event)"
        />
    </div>
</template>

<script>
import TaskCard from './TaskCard.vue';

export default {
    name: 'TaskList',

    components: {
        TaskCard
    },

    props: {
        tasks: {
            type: Array,
            required: true
        }
    },

    emits: ['complete-task', 'delete-task']
}
</script>

<style scoped>
.task-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.empty-state {
  text-align: center;
  padding: 40px 20px;
  background: white;
  border-radius: 8px;
  color: #555;
  font-size: 18px;
  line-height: 1.8;
}
</style>