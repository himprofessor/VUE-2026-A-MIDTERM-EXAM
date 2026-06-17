<template>
  <BaseCard>
    <div class="card">
    <div class="task-card" :class="{ completed: task.completed }">
      <span>{{ task.title }}</span>
        <div class="status">
            <p>Stutus * </p>
            <p @click="$emit('toggle-complete', task.id)">
                {{ task.completed ?  'Completed' :  'Pending' }}

            </p>
        </div>
    </div>
      <div class="actions">
        <button class="bt-com" @click="$emit('toggle-complete', task.id)"> Complete </button>
        <button class="bt-de" @click="$emit('delete-task', task.id)">Delete</button>
      </div>
    </div>
  </BaseCard>
</template>

<script setup>
defineProps({
  task: Object
})

defineEmits(['toggle-complete', 'delete-task'])
</script>

<style>
.card{
    display: flex;
    justify-content: space-between;
    background:rgb(243, 235, 220);
    padding: 12px;
}
.task-card {
  margin-top: 12px;
  justify-content: space-between;
  align-items: center;
  background: rgb(195, 232, 232);
  width: 64%;
  padding: 8px;
  
  border-radius: 8px;
}
.completed span {
  text-decoration: line-through;
  color: #888;
}
.status{
    display: flex;
}
.actions{
    margin-top: 12px;
    align-items: center;
    display: flex;
    align-content: center;
}
button{
    color: white;
    padding: 8px;
    border-radius: 8px;
    border: none;
    margin-right: 12px;
    
}
.bt-com{
    background: green;
}
.bt-de{
    background: red;

}

</style> 






