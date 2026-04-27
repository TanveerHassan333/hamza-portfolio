<template>
  <section id="projects" class="py-32 relative">
    <div class="container mx-auto px-6">
      <div
        v-motion
        :initial="{ opacity: 0, y: 50 }"
        :visible-once="{ opacity: 1, y: 0, transition: { duration: 600 } }"
        class="text-center mb-16"
      >
        <p class="text-cyan-400 font-mono text-sm tracking-widest mb-2">PORTFOLIO</p>
        <h2 class="text-5xl md:text-6xl font-display text-gradient">
          Featured Projects
        </h2>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div
          v-for="(project, index) in projects"
          :key="project.title"
          v-motion
          :initial="{ opacity: 0, y: 50 }"
          :visible-once="{ 
            opacity: 1, 
            y: 0, 
            transition: { duration: 600, delay: index * 100 } 
          }"
          ref="projectCards"
          class="project-card glass rounded-2xl overflow-hidden group cursor-pointer glow-card"
          @mouseenter="handleMouseEnter"
          @mouseleave="handleMouseLeave"
        >
          <!-- Image -->
          <div class="relative h-64 overflow-hidden">
            <img 
              :src="project.image" 
              :alt="project.title"
              class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
            />
            <div class="absolute inset-0 bg-gradient-to-t from-dark-900 via-dark-900/50 to-transparent opacity-60"></div>
          </div>

          <!-- Content -->
          <div class="p-6 space-y-4">
            <h3 class="text-2xl font-display text-cyan-400 group-hover:text-cyan-300 transition-colors">
              {{ project.title }}
            </h3>
            <p class="text-gray-400 text-sm leading-relaxed">
              {{ project.description }}
            </p>

            <!-- Tech Stack -->
            <div class="flex flex-wrap gap-2">
              <span 
                v-for="tech in project.tech" 
                :key="tech"
                class="px-3 py-1 bg-cyan-500/10 border border-cyan-500/30 rounded-full text-xs text-cyan-400 font-mono"
              >
                {{ tech }}
              </span>
            </div>

            <!-- Links -->
            <div class="flex gap-4 pt-4">
              <a 
                :href="project.liveUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="flex items-center gap-2 text-sm text-cyan-400 hover:text-cyan-300 transition-colors magnetic"
              >
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
                </svg>
                Live Demo
              </a>
              <a 
                :href="project.codeUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="flex items-center gap-2 text-sm text-gray-400 hover:text-cyan-400 transition-colors magnetic"
              >
                <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/>
                </svg>
                Code
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import VanillaTilt from 'vanilla-tilt'

const projectCards = ref([])

const projects = [
  {
    title: 'JuiceBar Office',
    description: 'Complete business management system for juice bar operations with multi-location support, inventory tracking, order management, sales analytics, and comprehensive reporting dashboard.',
    image: 'https://images.unsplash.com/photo-1600880292203-757bb62b4baf?w=800&h=600&fit=crop',
    tech: ['Vue.js', 'Dashboard', 'Multi-location', 'Analytics'],
    liveUrl: 'https://juicebaroffice.com/',
    codeUrl: '#',
  },
  {
    title: 'ExpressFlow',
    description: 'Comprehensive warehouse management system with real-time dashboard, inventory tracking, receipt management, and order processing. Features inbound/outbound performance metrics and advanced filtering.',
    image: 'https://images.unsplash.com/photo-1586528116311-ad8dd3c8310d?w=800&h=600&fit=crop',
    tech: ['Vue.js', 'Dashboard', 'Real-time', 'Analytics'],
    liveUrl: 'https://expressflow.us',
    codeUrl: '#',
  },
  {
    title: 'Handithowr',
    description: 'E-commerce platform with intuitive UI, product management, and seamless checkout experience.',
    image: 'https://images.unsplash.com/photo-1557821552-17105176677c?w=800&h=600&fit=crop',
    tech: ['Vue.js', 'Vuetify', 'Pinia', 'REST API'],
    liveUrl: '#',
    codeUrl: '#',
  },
  {
    title: 'Dermafyne',
    description: 'Healthcare application for dermatology services with appointment booking and patient management.',
    image: 'https://images.unsplash.com/photo-1576091160399-112ba8d25d1d?w=800&h=600&fit=crop',
    tech: ['Vue.js', 'Tailwind CSS', 'Pinia', 'Vuetify'],
    liveUrl: '#',
    codeUrl: '#',
  },
]

const handleMouseEnter = (e) => {
  e.currentTarget.style.transform = 'translateY(-8px)'
}

const handleMouseLeave = (e) => {
  e.currentTarget.style.transform = 'translateY(0)'
}

onMounted(() => {
  // Initialize VanillaTilt on project cards
  projectCards.value.forEach(card => {
    if (card) {
      VanillaTilt.init(card, {
        max: 5,
        speed: 400,
        glare: true,
        'max-glare': 0.2,
      })
    }
  })
})
</script>

<style scoped>
.project-card {
  transition: transform 0.3s ease;
}
</style>
