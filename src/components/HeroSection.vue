<template>
  <section class="relative min-h-screen flex items-center justify-center overflow-hidden">
    <!-- Animated Background -->
    <div class="absolute inset-0">
      <canvas ref="canvas" class="w-full h-full"></canvas>
    </div>

    <!-- Gradient Overlay -->
    <div class="absolute inset-0 bg-gradient-to-b from-transparent via-dark-900/50 to-dark-900"></div>

    <!-- Content -->
    <div class="relative z-10 container mx-auto px-6 text-center">
      <div
        v-motion
        :initial="{ opacity: 0, y: 100 }"
        :enter="{ opacity: 1, y: 0, transition: { duration: 800, delay: 200 } }"
      >
        <p class="text-cyan-400 font-mono text-sm md:text-base mb-4 tracking-widest">
          FRONTEND VUE.JS DEVELOPER
        </p>
      </div>

      <h1
        v-motion
        :initial="{ opacity: 0, y: 100 }"
        :enter="{ opacity: 1, y: 0, transition: { duration: 800, delay: 400 } }"
        class="font-display text-6xl md:text-8xl lg:text-9xl mb-6 glow-cyan"
      >
        HAMZA ANJUM
      </h1>

      <p
        v-motion
        :initial="{ opacity: 0, y: 100 }"
        :enter="{ opacity: 1, y: 0, transition: { duration: 800, delay: 600 } }"
        class="text-gray-400 text-lg md:text-xl max-w-2xl mx-auto mb-12"
      >
        Creating dynamic and responsive web applications with Vue.js, Nuxt.js, and modern frontend technologies
      </p>

      <div
        v-motion
        :initial="{ opacity: 0, y: 100 }"
        :enter="{ opacity: 1, y: 0, transition: { duration: 800, delay: 800 } }"
        class="flex flex-col sm:flex-row gap-4 justify-center"
      >
        <a
          href="#projects"
          class="magnetic px-8 py-4 bg-cyan-500 hover:bg-cyan-600 text-dark-900 font-bold rounded-lg transition-all hover:scale-105 hover:shadow-[0_0_30px_rgba(0,240,255,0.5)]"
        >
          View My Work
        </a>
        <a
          href="#contact"
          class="magnetic px-8 py-4 glass hover:bg-white/10 text-cyan-400 font-bold rounded-lg transition-all hover:scale-105 border border-cyan-500/50"
        >
          Get In Touch
        </a>
      </div>
    </div>

    <!-- Scroll Indicator -->
    <div
      v-motion
      :initial="{ opacity: 0 }"
      :enter="{ opacity: 1, transition: { duration: 800, delay: 1200 } }"
      class="absolute bottom-8 left-1/2 -translate-x-1/2 animate-bounce"
    >
      <div class="w-6 h-10 border-2 border-cyan-400/50 rounded-full flex items-start justify-center p-2">
        <div class="w-1 h-3 bg-cyan-400 rounded-full animate-pulse"></div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const canvas = ref(null)

onMounted(() => {
  const ctx = canvas.value.getContext('2d')
  canvas.value.width = window.innerWidth
  canvas.value.height = window.innerHeight

  const particles = []
  const particleCount = 100

  class Particle {
    constructor() {
      this.x = Math.random() * canvas.value.width
      this.y = Math.random() * canvas.value.height
      this.size = Math.random() * 2 + 1
      this.speedX = Math.random() * 0.5 - 0.25
      this.speedY = Math.random() * 0.5 - 0.25
    }

    update() {
      this.x += this.speedX
      this.y += this.speedY

      if (this.x > canvas.value.width) this.x = 0
      if (this.x < 0) this.x = canvas.value.width
      if (this.y > canvas.value.height) this.y = 0
      if (this.y < 0) this.y = canvas.value.height
    }

    draw() {
      ctx.fillStyle = 'rgba(0, 240, 255, 0.5)'
      ctx.beginPath()
      ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2)
      ctx.fill()
    }
  }

  for (let i = 0; i < particleCount; i++) {
    particles.push(new Particle())
  }

  function animate() {
    ctx.clearRect(0, 0, canvas.value.width, canvas.value.height)
    
    particles.forEach(particle => {
      particle.update()
      particle.draw()
    })

    // Connect nearby particles
    particles.forEach((a, i) => {
      particles.slice(i + 1).forEach(b => {
        const dx = a.x - b.x
        const dy = a.y - b.y
        const distance = Math.sqrt(dx * dx + dy * dy)

        if (distance < 100) {
          ctx.strokeStyle = `rgba(0, 240, 255, ${0.2 * (1 - distance / 100)})`
          ctx.lineWidth = 0.5
          ctx.beginPath()
          ctx.moveTo(a.x, a.y)
          ctx.lineTo(b.x, b.y)
          ctx.stroke()
        }
      })
    })

    requestAnimationFrame(animate)
  }

  animate()

  window.addEventListener('resize', () => {
    canvas.value.width = window.innerWidth
    canvas.value.height = window.innerHeight
  })
})
</script>
