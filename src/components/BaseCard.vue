<template>
  <div class="base-card">
    <slot></slot>
  </div>
</template>

<style scoped>
.base-card {
  border: none;
  border-radius: 6px;
  padding: 12px;
  margin-bottom: 12px;
  background-color: #bac7cb;
}
.base-card:last-child {
  margin-bottom: 0;
}
</style>
