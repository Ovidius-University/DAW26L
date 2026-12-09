<script setup lang="ts">
const route = useRoute()

console.log(route)
</script>

<template>
    <h1>Car Page</h1>
    {{ route.params.id }}
</template>