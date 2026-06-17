<template>

  <div class="app">
    <header class="header">
      <div class="inner">
        <div class="left">
          <span class="icon">📋</span>
          <div>
            <h1 class="header-title">My Tasks</h1>
            <p class="subtitle" v-if="tasks.length > 0">
              <span class="pending-count">{{ pendingCount }} pending</span>
              <span class="sep">·</span>
              <span class="done-count">{{ completedCount }} completed</span>
            </p>
            <p class="subtitle" v-else>All clear for today!</p>
          </div>
        </div>
      </div>
    </header>

    <main class="main">
      <TaskList
        :tasks="tasks"
        @complete="handleComplete"
        @delete="handleDelete"
      />
    </main>
  </div>

</template>

<script setup>
import { ref, computed } from 'vue'
import TaskList from './components/TaskList.vue'
import './asset/App.css'

const tasks = ref([

  { id: 1, 
    title: 'Finish Vue homework', 
  completed: false 
},
  { id: 2, 
    title: 'Buy groceries', 
    completed: true 
  },
  { id: 3, 
    title: 'Call the dentist',
     completed: false 
    
    },
  { id: 4, 
    title: 'Read one chapter of a book', 
    completed: false 
  }
])

const pendingCount = computed(() => tasks.value.filter(t => !t.completed).length)
const completedCount = computed(() => tasks.value.filter(t => t.completed).length)

function handleComplete(id) {
  const task = tasks.value.find(t => t.id === id)
  if (task) task.completed = true
}

function handleDelete(id) {
  tasks.value = tasks.value.filter(t => t.id !== id)
}
</script>


