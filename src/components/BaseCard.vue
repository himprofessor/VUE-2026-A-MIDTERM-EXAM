<template>
  <div class="base-card">
    <slot></slot>
  </div>
</template>

<style scoped>
.base-card {
  background-color: #ffffff;
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  padding: 2rem;
  margin-bottom: 1rem;
  border: 1px solid #e0e0e0;
  transition: transform 0.2s ease;
}

.base-card:hover {
  transform: translateY(-2px);
}
</style>
