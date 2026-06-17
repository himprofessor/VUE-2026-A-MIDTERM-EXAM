<template>
  <div class="card">
    <slot></slot>
  </div>
</template>

<script setup></script>

<style scoped>
.card {
  border: 2px solid gray;
  border-radius: 16px;
  width: 300px;
  padding: 10px;
  text-align: start;
}
</style>
