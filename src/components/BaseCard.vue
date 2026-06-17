<template>
  <div class="card">
    <slot></slot>
  </div>
</template>

<style scoped>

.card{
    /* display: flex; */
    grid-template-rows: 4;
    padding: 10px;
    margin: 16px;
    border-radius: 8px;
    width: 300px;
    border:2px solid teal;
}
</style>
