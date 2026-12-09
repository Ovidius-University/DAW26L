<!-- JS/TS -->
<script setup lang="ts">
const { data } = await useFetch("/api/cars")

console.log("data:", data.value)
</script>

<template>
    <h1>Cars</h1>
    <CarForm />
    <CarCard 
      v-for="(car, index) in data"
      :key="index"
      :car="car"
    />
</template>