<template>
  <section id="skills" class="py-32 relative">
    <div class="container mx-auto px-6">
      <div
        v-motion
        :initial="{ opacity: 0, y: 50 }"
        :visible-once="{ opacity: 1, y: 0, transition: { duration: 600 } }"
        class="text-center mb-16"
      >
        <p class="text-cyan-400 font-mono text-sm tracking-widest mb-2">EXPERTISE</p>
        <h2 class="text-5xl md:text-6xl font-display text-gradient">
          Skills & Technologies
        </h2>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div
          v-for="(category, index) in skills"
          :key="category.name"
          v-motion
          :initial="{ opacity: 0, y: 50 }"
          :visible-once="{ 
            opacity: 1, 
            y: 0, 
            transition: { duration: 600, delay: index * 100 } 
          }"
          class="glass rounded-2xl p-8 hover:bg-white/10 transition-all group glow-card"
        >
          <div class="flex items-center gap-4 mb-6">
            <div class="w-12 h-12 rounded-lg bg-cyan-500/20 flex items-center justify-center text-2xl group-hover:scale-110 transition-transform">
              {{ category.icon }}
            </div>
            <h3 class="text-2xl font-display text-cyan-400">{{ category.name }}</h3>
          </div>

          <div class="space-y-4">
            <div v-for="skill in category.items" :key="skill.name">
              <div class="flex justify-between mb-2">
                <span class="text-gray-300 text-sm">{{ skill.name }}</span>
                <span class="text-cyan-400 text-sm font-mono">{{ skill.level }}%</span>
              </div>
              <div class="h-2 bg-dark-700 rounded-full overflow-hidden">
                <div 
                  class="h-full bg-gradient-to-r from-cyan-500 to-cyan-600 rounded-full transition-all duration-1000 ease-out"
                  :style="{ width: isVisible ? `${skill.level}%` : '0%' }"
                ></div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const isVisible = ref(false)

const skills = [
  {
    name: 'Vue.js Ecosystem',
    icon: '⚡',
    items: [
      { name: 'Vue.js 3', level: 95 },
      { name: 'Nuxt.js 3', level: 90 },
      { name: 'Vue Router', level: 95 },
      { name: 'Pinia', level: 90 },
    ]
  },
  {
    name: 'State Management',
    icon: '🔄',
    items: [
      { name: 'Vuex', level: 90 },
      { name: 'Pinia', level: 90 },
      { name: 'Composition API', level: 95 },
      { name: 'Options API', level: 95 },
    ]
  },
  {
    name: 'UI Frameworks',
    icon: '🎨',
    items: [
      { name: 'Vuetify', level: 95 },
      { name: 'Tailwind CSS', level: 90 },
      { name: 'Bootstrap', level: 90 },
      { name: 'Responsive Design', level: 95 },
    ]
  },
  {
    name: 'Web Technologies',
    icon: '🌐',
    items: [
      { name: 'HTML5', level: 95 },
      { name: 'CSS3', level: 95 },
      { name: 'JavaScript (ES6+)', level: 90 },
      { name: 'REST APIs', level: 85 },
    ]
  },
  {
    name: 'Design & UX',
    icon: '✨',
    items: [
      { name: 'UI/UX Design', level: 90 },
      { name: 'Design Systems', level: 85 },
      { name: 'Accessibility', level: 85 },
      { name: 'User Experience', level: 90 },
    ]
  },
]

onMounted(() => {
  // Trigger animation after component mounts
  setTimeout(() => {
    isVisible.value = true
  }, 300)
})
</script>
