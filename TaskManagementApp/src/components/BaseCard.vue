<template>
<div class="base-card">
    <slot></slot>
</div>
</template>

<style scoped>
.base-card 
{
    border: 1px solid rgba(53, 52, 52, 0.08);
    background-color: #f2effa;
    border-radius: 12px;
    padding: 1.5rem;
    margin-bottom: 1.5rem;
    box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
    transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.base-card:hover 
{
    transform: translateY(-4px);
    box-shadow: 0 10px 15px -3px rgba(206, 66, 66, 0.1);
    border-color: rgb(22, 5, 99);
}
</style>

