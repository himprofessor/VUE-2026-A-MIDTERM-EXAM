<script setup>
import TaskCard from "./TaskCard.vue";

defineProps({
    tasks: {
        type: Array,
        required: true,
    },
});

const emit = defineEmits([
    "complete-task",
    "delete-task",
    ]);
    </script>

    <template>
        <div v-if="tasks.length > 0">
            <TaskCard v-for="task in tasks" :key="task.id" :task="task" @complete-task="emit('complete-task', $event)"
                @delete-task="emit('delete-task', $event)" />
        </div>

        <div v-else class="empty-state">
            <h2>🎉 No tasks left!</h2>
            <p>Enjoy your free time.</p>
        </div>
    </template>

    <style scoped>
    .empty-state {
        text-align: center;
        background: rgb(247, 247, 247);
        padding: 40px;
        border-radius: 10px;
        box-shadow: 0 8px 24px rgba(105, 40, 50, 0.5);
    }
</style>