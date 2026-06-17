<template>
  <div class="base-card">
    <slot></slot>
  </div>
</template>

<style>
.base-card {
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 12px;
  background: white;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}
</style>
