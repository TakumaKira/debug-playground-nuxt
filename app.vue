<template>
  <div>
    <NuxtRouteAnnouncer />
    <NuxtWelcome />
    <button @click="triggerClientDebugger">Trigger Client Debugger</button>
    <button @click="triggerServerDebugger">Trigger Server Debugger</button>
  </div>
</template>

<script setup lang="ts">
function triggerClientDebugger() {
  debugger;
}
async function triggerServerDebugger() {
  const { data } = await useFetch('/api/debug', { method: 'GET' });
  console.log(JSON.stringify(data.value, null, 2));
}
</script>
