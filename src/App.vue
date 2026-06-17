<script setup>
import { ref, computed } from 'vue'
import { useStorage } from '@vueuse/core'
import TaskList from './components/TaskList.vue'

const tasks = useStorage('tasks', [
  {
    id: 1,
    title: 'Finish Vue homework',
    completed: false
  },
  {
    id: 2,
    title: 'Buy groceries',
    completed: true
  },
  {
    id: 3,
    title: 'Call the dentist',
    completed: false
  },
  {
    id: 4,
    title: 'Read one chapter of a book',
    completed: false
  }
])

const newTaskTitle = ref('')
const showForm = ref(false)

const pendingCount = computed(() => tasks.value.filter(t => !t.completed).length)
const completedCount = computed(() => tasks.value.filter(t => t.completed).length)

function completeTask(taskId) {
  const task = tasks.value.find(t => t.id === taskId)
  if (task) {
    task.completed = !task.completed
  }
}

function deleteTask(taskId) {
  tasks.value = tasks.value.filter(t => t.id !== taskId)
}

function addTask() {
  const title = newTaskTitle.value.trim()
  if (!title) return
  tasks.value.unshift({
    id: Date.now(),
    title,
    completed: false
  })
  newTaskTitle.value = ''
  showForm.value = false
}

function clearCompleted() {
  tasks.value = tasks.value.filter(t => !t.completed)
}
</script>

<template>
  <div class="app">
    <header class="app-header">
      <div class="header-top">
        <div class="header-text">
          <h1 class="app-title">My Tasks</h1>
          <p class="app-subtitle">
            {{ pendingCount }} task{{ pendingCount !== 1 ? 's' : '' }} remaining
          </p>
        </div>
        <button
          class="btn btn-add"
          :class="{ 'btn-active': showForm }"
          @click="showForm = !showForm"
          :title="showForm ? 'Close' : 'Add task'"
        >
          <span class="btn-icon">{{ showForm ? '✕' : '+' }}</span>
        </button>
      </div>

      <Transition name="slide">
        <div v-if="showForm" class="add-form">
          <input
            v-model="newTaskTitle"
            @keyup.enter="addTask"
            @keyup.escape="showForm = false"
            placeholder="What do you need to do?"
            class="task-input"
            ref="taskInput"
            autofocus
          />
          <div class="form-actions">
            <button class="btn btn-cancel" @click="showForm = false">Cancel</button>
            <button
              class="btn btn-submit"
              :disabled="!newTaskTitle.trim()"
              @click="addTask"
            >
              Add Task
            </button>
          </div>
        </div>
      </Transition>
    </header>

    <main class="app-main">
      <Transition name="fade" mode="out-in">
        <TaskList
          :tasks="tasks"
          @complete="completeTask"
          @delete="deleteTask"
        />
      </Transition>
    </main>
  </div>
</template>

<style>
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  display: flex;
  justify-content: center;
  padding: 0 16px;
}

#app {
  width: 100%;
}
</style>

<style scoped>
.app {
  max-width: 640px;
  margin: 0 auto;
  padding: 40px 0 60px;
  width: 100%;
}

.app-header {
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  border-radius: 20px;
  padding: 28px 24px 24px;
  margin-bottom: 20px;
  box-shadow: 0 4px 24px rgba(0, 0, 0, 0.1);
}

.header-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}

.header-text {
  flex: 1;
}

.app-title {
  font-size: 1.75rem;
  font-weight: 800;
  color: #1f2937;
  margin: 0 0 4px 0;
  letter-spacing: -0.025em;
}

.app-subtitle {
  font-size: 0.95rem;
  color: #6b7280;
  margin: 0;
}

/* Stats Bar */
.stats-bar {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
  margin-top: 20px;
  padding-top: 16px;
  border-top: 1px solid #f3f4f6;
}

.stat {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
}

.stat-value {
  font-size: 1.25rem;
  font-weight: 700;
  color: #1f2937;
}

.stat-label {
  font-size: 0.78rem;
  font-weight: 500;
  color: #9ca3af;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.stat-divider {
  width: 1px;
  height: 32px;
  background: #e5e7eb;
}

/* Add Button */
.btn-add {
  width: 40px;
  height: 40px;
  border-radius: 12px;
  background: #6366f1;
  color: #fff;
  border: none;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  font-size: 1.3rem;
  transition: all 0.2s ease;
  flex-shrink: 0;
  margin-left: 12px;
}

.btn-add:hover {
  background: #4f46e5;
  transform: rotate(90deg);
}

.btn-active {
  background: #ef4444;
}

.btn-active:hover {
  background: #dc2626;
  transform: rotate(90deg);
}

.btn-icon {
  line-height: 1;
}

/* Add Form */
.add-form {
  margin-top: 16px;
  padding-top: 16px;
  border-top: 1px solid #f3f4f6;
}

.task-input {
  width: 100%;
  padding: 14px 16px;
  border: 2px solid #e5e7eb;
  border-radius: 12px;
  font-size: 0.95rem;
  font-family: inherit;
  outline: none;
  transition: border-color 0.2s ease;
  background: #f9fafb;
}

.task-input:focus {
  border-color: #6366f1;
  background: #fff;
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.1);
}

.task-input::placeholder {
  color: #9ca3af;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
  margin-top: 12px;
}

/* General Buttons */
.btn {
  padding: 10px 20px;
  border: none;
  border-radius: 10px;
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  font-family: inherit;
  transition: all 0.2s ease;
}

.btn-cancel {
  background: #f3f4f6;
  color: #6b7280;
}

.btn-cancel:hover {
  background: #e5e7eb;
}

.btn-submit {
  background: #6366f1;
  color: #ffffff;
}

.btn-submit:hover:not(:disabled) {
  background: #4f46e5;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
}

.btn-submit:disabled {
  background: #c7d2fe;
  cursor: not-allowed;
}

.btn-clear {
  width: 100%;
  padding: 14px;
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(10px);
  color: rgba(255, 255, 255, 0.9);
  font-weight: 500;
  border-radius: 14px;
  letter-spacing: 0.01em;
}

.btn-clear:hover {
  background: rgba(255, 255, 255, 0.25);
}

/* Transitions */
.slide-enter-active,
.slide-leave-active {
  transition: all 0.3s ease;
  overflow: hidden;
}

.slide-enter-from,
.slide-leave-to {
  opacity: 0;
  max-height: 0;
  padding-top: 0;
  margin-top: 0;
}

.slide-enter-to,
.slide-leave-from {
  opacity: 1;
  max-height: 100px;
}

</style>



