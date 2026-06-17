<template>
  <div class="card">
    <slot></slot>
  </div>
</template>

<script>
export default {
  name: 'BaseCard'
};
</script>

<style>
.card {
  width: 420px;              
  max-width: 95%;            
  margin: 15px auto;          
  border: 1px solid #e0e0e0;
  border-radius: 10px;
  background: #fff;
  padding: 20px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.08); 
  transition: transform 0.15s ease;
}

.card:hover {
  transform: translateY(-2px); 
}
</style>
