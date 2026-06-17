<template>
  <div class="base-card">
    <slot></slot>
  </div>
</template>


<script>
export default {
  name: 'BaseCard'
}
</script>


<style scoped>
.base-card {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 15px;
  margin-bottom: 15px;
  background-color: #f9f9f9;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}
</style>