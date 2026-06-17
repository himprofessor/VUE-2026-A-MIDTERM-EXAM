<template>
    <div class="card">
        <slot></slot>
    </div>
</template>
<style scoped>
.card {
  background: white;
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 20px;
  margin-bottom: 15px;

  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}
</style>