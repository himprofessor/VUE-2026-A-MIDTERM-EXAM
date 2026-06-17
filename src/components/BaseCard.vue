<template>
    <div class="card">
        <slot></slot>
    </div>
</template>

<style scoped>
.card {
    background: rgb(238, 235, 235);
    border-radius: 10px;
    padding: 16px;
    margin-bottom: 15px;
    box-shadow: 0 8px 24px rgba(105, 40, 5, 0.5);
}
</style>