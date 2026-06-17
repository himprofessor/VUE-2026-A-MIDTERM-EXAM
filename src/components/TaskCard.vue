<script setup>
defineProps({
    title: { type: String, required: true },
    completed: {type: String, required: true}
})
</script>

<template>
    <!-- <div class="task-card">
        <div class="title">{{ title }}</div>
        <div class="status-badge">Status: 
            <ul>
                <li>{{ status }}</li>
            </ul>
        </div>
        <div class="button">
            <div class="status">{{ status }}</div>
            <button>Delete</button>
        </div>
    </div> -->

    <div class="task-card" :class="'task-card--' + status">
        <div>
            <div class="card-info">
                <div class="card-title">{{ title }}</div>
                <div class="card-due">
                    <i class="status">Status:</i>
                    {{ completed }}
                </div>
            </div>
        </div>
        <span class="status-badge" :class="'status-badge--' + completed">
            {{ status === 'completed' ? 'Completed' : 'Pending' }}
        </span>
        <div>
            <button>Complete</button>
            <button>Delete</button>
        </div>
    </div>
</template>