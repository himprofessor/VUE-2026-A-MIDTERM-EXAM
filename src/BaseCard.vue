<template>
    <div class="card">
        <slot></slot>
    </div>
</template>
<style>
    .card{
        border: 1px solid ;
        padding: 12px;
        border-radius: 18px;
    }
    button{
        margin: 12px;
        background: rgb(107, 160, 235);
        color: white;
        border: 5px ;
        border-radius: 6px;
        padding: 8px;
    }
    .pending{
        color: red;
    }
    .delete{
        background: red ;
    }
    .no-task{
        font-size: 24px;
        color: green;
    }
</style>