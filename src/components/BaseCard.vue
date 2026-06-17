<template>
  <div class="base-card">
    <slot>DO YOUR PRICE TASKs</slot>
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
    background-color: antiquewhite;
    background-image: url('https://i.pinimg.com/originals/ba/49/67/ba49672351ba981dca8f9623c16f06bd.gif');
    background-repeat: no-repeat;
    background-position:  center; 
    background-size: 350px;
  transform: translateY(-5px);
}
</style>
