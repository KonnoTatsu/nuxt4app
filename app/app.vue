<script setup lang="ts">
  const msg = ref<string>("hi!")
</script>
<template>
  <div>
    <NuxtRouteAnnouncer />
    <h1>{{ msg }}</h1>
    <NuxtWelcome />
  </div>
</template>
