<template>
  <div class="base-card">
    <!-- Header Slot -->
    <header v-if="$slots.header" class="card-header">
      <slot name="header"></slot>
    </header>
    
    <!-- Main Content Slot -->
    <main class="card-body">
      <slot></slot>
    </main>
  </div>
</template>

<style scoped>
.base-card {
  background: #ffffff;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  padding: 24px;
  margin: 16px auto;
  max-width: 500px;
}
.card-header {
  border-bottom: 2px solid #f4f4f5;
  padding-bottom: 12px;
  margin-bottom: 16px;
}
</style>
