<script setup lang="ts">
async function saveCar(e) {
  e.preventDefault();

  var title = document.getElementById("input-title").value;
  var km = document.getElementById("input-km").value;
  var color = document.getElementById("input-color").value;

  const response = await $fetch("/api/cars/create", {
    method: "POST",
    body: {
      title,
      km: Number(km),
      color,
      modelId: 1,
    },
  });

  console.log(response);
}
</script>

<template>
  <h2>Add a new car</h2>
  <form>
    <input id="input-title" placeholder="Title" />
    <input id="input-km" placeholder="KM" />
    <input id="input-color" placeholder="Color" />
    <button @click="saveCar">Submit</button>
  </form>
</template>
