<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue'

interface Particle {
  id: number
  x: number
  y: number
  speed: number
  opacity: number
}

defineProps<{
  showGrid?: boolean
}>()

const colorMode = useColorMode()
const gridBackground = computed(() => `linear-gradient(${colorMode.value === 'dark' ? 'rgba(255,255,255,0.1)' : 'rgba(0,0,0,0.1)'} 1px, transparent 1px), linear-gradient(90deg, ${colorMode.value === 'dark' ? 'rgba(255,255,255,0.1)' : 'rgba(0,0,0,0.1)'} 1px, transparent 1px)`)

const mousePos = ref<{ x: number, y: number } | null>(null)

function updateMouse(e: MouseEvent) {
  mousePos.value = { x: e.clientX, y: e.clientY }
}

const particles = ref<Particle[]>([])
let animationId: number

onMounted(() => {
  // Generate random particles
  for (let i = 0; i < 30; i++) {
    particles.value.push({
      id: i,
      x: Math.random() * window.innerWidth,
      y: Math.random() * window.innerHeight,
      speed: 0.5 + Math.random() * 2,
      opacity: 0.1 + Math.random() * 0.4,
    })
  }

  // Animate particles
  const animateParticles = () => {
    particles.value.forEach((particle) => {
      particle.y -= particle.speed
      if (particle.y < -20) {
        particle.y = window.innerHeight + 20
        particle.x = Math.random() * window.innerWidth
      }
    })
    animationId = requestAnimationFrame(animateParticles)
  }
  animateParticles()
})

onUnmounted(() => {
  cancelAnimationFrame(animationId)
})
</script>

<template>
  <div class="inset-0 absolute overflow-hidden" @mousemove="updateMouse" @mouseleave="mousePos = null">
    <!-- Particle Animation -->
    <div
      v-for="particle in particles"
      :key="particle.id"
      class="bg-tech-accent rounded-full h-1 w-1 pointer-events-none absolute"
      :style="{
        left: `${particle.x}px`,
        top: `${particle.y}px`,
        opacity: particle.opacity,
      }"
    />

    <!-- Gradient Orbs -->
    <div class="bg-tech-primary/20 rounded-full h-96 w-96 pointer-events-none duration-4000 left-20 top-20 absolute animate-pulse blur-3xl" />
    <div class="bg-tech-secondary/20 rounded-full h-80 w-80 pointer-events-none duration-5000 delay-1000 right-20 top-40 absolute animate-pulse blur-3xl" />
    <div class="bg-tech-accent/20 rounded-full h-64 w-64 pointer-events-none duration-3000 delay-2000 bottom-20 left-1/3 absolute animate-pulse blur-3xl" />

    <!-- Optional Grid Overlay -->
    <div v-if="showGrid" class="opacity-30 pointer-events-none inset-0 absolute">
      <div
        class="line inset-0 absolute"
        :style="{ backgroundImage: gridBackground }"
        style="background-size: 50px 50px;"
      />
    </div>

    <!-- Mouse Glow Effect -->
    <div
      v-if="mousePos"
      class="pointer-events-none absolute"
      :style="{
        left: `${mousePos.x - 150}px`,
        top: `${mousePos.y - 150}px`,
        width: '300px',
        height: '300px',
        background: 'radial-gradient(circle, rgba(255,255,255,0.2) 0%, transparent 70%)',
        filter: 'blur(20px)',
      }"
    />
  </div>
</template>

<style scoped>
.line {
  background-size: 50px 50px;
  animation: scrollGrid 10s linear infinite;
}

@keyframes scrollGrid {
  0% { background-position: 0 0; }
  50% { background-position: 25px 25px; }
  100% { background-position: 50px 50px; }
}
</style>
