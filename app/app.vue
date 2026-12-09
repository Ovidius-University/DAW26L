<!-- HTML -->
<template>
  <div>
    <h1>DAW26L Test</h1>

    <div style="display: flex; gap: 12px;">
      <NuxtLink to="/">Home</NuxtLink>
      <NuxtLink to="/cars">Cars</NuxtLink>
      <NuxtLink to="/cars/add">Add New Car</NuxtLink>
    </div>

    <NuxtPage />
  </div>
</template>

<!-- CSS -->
<style>
form {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
</style>