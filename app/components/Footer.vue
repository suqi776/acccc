<script setup lang="ts">
const color = useColorMode()

useHead({
  meta: [{
    id: 'theme-color',
    name: 'theme-color',
    content: () => color.value === 'dark' ? '#222222' : '#ffffff',
  }],
})

function toggleDark() {
  color.preference = color.value === 'dark' ? 'light' : 'dark'
}
</script>

<template>
  <nav text-xl inline-flex gap-2 w-full justify-center>
    <button icon-btn title="Toggle Dark Mode" @click="toggleDark">
      <div i-carbon-sun dark:i-carbon-moon />
    </button>

    <a
      i-carbon-logo-github icon-btn
      rel="noreferrer"
      href="https://github.com/suqi776/acccc"
      target="_blank"
      title="GitHub"
    />
  </nav>
</template>
