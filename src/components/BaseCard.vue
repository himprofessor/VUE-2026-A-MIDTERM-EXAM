<template>
  <div class="base-card" :class="{ 'completed': completed }">
    <slot />
  </div>
</template>

<script setup>
defineProps({
  completed: {
    type: Boolean,
    default: false
  }
})
</script>

<style scoped>
.base-card {
  border-radius: 16px;
  padding: 18px 20px;
  margin-bottom: 12px;
  background: #ffffff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06), 0 1px 2px rgba(0, 0, 0, 0.04);
  transition: all 0.25s ease;
  border: 1px solid transparent;
  position: relative;
  overflow: hidden;
}

.base-card::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0;
  bottom: 0;
  width: 4px;
  background: #6366f1;
  border-radius: 0 2px 2px 0;
  opacity: 0;
  transition: opacity 0.25s ease;
}

.base-card:hover {
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.08), 0 2px 4px rgba(0, 0, 0, 0.04);
  transform: translateY(-2px);
  border-color: #e5e7eb;
}

.base-card:hover::before {
  opacity: 1;
}

.base-card.completed {
  opacity: 0.7;
}

.base-card.completed::before {
  background: #10b981;
  opacity: 1;
}
</style>
