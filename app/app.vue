<script setup lang="ts">
import { appName } from '@/constants'

useHead({
  title: appName,
})
</script>

<template>
  <div>
    <VitePwaManifest />
    <NuxtPage />
  </div>
</template>

<style>
html.dark {
  color-scheme: dark;
}
</style>
