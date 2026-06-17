<script setup>
defineProps({
    title: { type: String, required: true },
    status: { type: String, required: true }
})

const emit = defineEmits(['delete', 'complete']);

function destroy(){
    emit('delete')
}

function complete(){
    emit('complete')
}
</script>

<template>

    <div class="task-card" :class="'task-card' + status">
        <div>
            <div class="card-info">
                <div class="card-title">{{ title }}</div>
                <div class="card-status">Status:
                    {{ status === 'completed' ? 'Completed' : 'Pending' }}
                </div>
            </div>
        </div>
        <div class="button">
            <button @click="complete">
                Complete
            </button>
            <button @click="destroy">
                Delete
            </button>
        </div>
    </div>
</template>