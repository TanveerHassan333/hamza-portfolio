<template>
  <section id="about" class="py-32 relative overflow-hidden">
    <div class="container mx-auto px-6">
      <div class="grid md:grid-cols-2 gap-12 items-center">
        <!-- Image Side -->
        <div
          v-motion
          :initial="{ opacity: 0, x: -100 }"
          :visible-once="{ opacity: 1, x: 0, transition: { duration: 800 } }"
          class="relative"
        >
          <div class="relative w-full aspect-square max-w-md mx-auto">
            <!-- Glowing Border -->
            <div class="absolute inset-0 bg-gradient-to-br from-cyan-500 to-cyan-600 rounded-2xl blur-xl opacity-30"></div>
            
            <!-- Image Container -->
            <div class="relative glass rounded-2xl overflow-hidden border-2 border-cyan-500/30">
              <img 
                src="/projects/hamzaAi.jpeg" 
                alt="Hamza Anjum - Frontend Vue.js Developer"
                class="w-full h-full object-cover"
              />
            </div>

            <!-- Floating Elements -->
            <div class="absolute -top-4 -right-4 w-24 h-24 bg-cyan-500/20 rounded-full blur-2xl animate-float"></div>
            <div class="absolute -bottom-4 -left-4 w-32 h-32 bg-cyan-600/20 rounded-full blur-2xl animate-float" style="animation-delay: 1s;"></div>
          </div>
        </div>

        <!-- Content Side -->
        <div class="space-y-6">
          <div
            v-motion
            :initial="{ opacity: 0, y: 50 }"
            :visible-once="{ opacity: 1, y: 0, transition: { duration: 600, delay: 200 } }"
          >
            <p class="text-cyan-400 font-mono text-sm tracking-widest mb-2">ABOUT ME</p>
            <h2 class="text-5xl md:text-6xl font-display text-gradient mb-6">
              Who I Am
            </h2>
          </div>

          <div
            v-motion
            :initial="{ opacity: 0, y: 50 }"
            :visible-once="{ opacity: 1, y: 0, transition: { duration: 600, delay: 400 } }"
            class="space-y-4 text-gray-400 leading-relaxed"
          >
            <p>
              I'm <span class="text-cyan-400 font-semibold">Hamza Anjum</span>, a dedicated frontend Vue.js developer 
              with a passion for creating dynamic and responsive web applications.
            </p>
            <p>
              Specializing in Vue.js, Vue Router, Nuxt.js, Pinia, and Vuex, I excel in developing efficient state 
              management solutions that enhance user experiences. My strong design knowledge, coupled with expertise 
              in Vuetify and Tailwind CSS, allows me to effectively translate design concepts into functional and 
              visually appealing interfaces.
            </p>
            <p>
              I am committed to following best practices in both development and design, consistently delivering 
              high-quality projects that meet and exceed client expectations. Based in Islamabad, Pakistan, I'm 
              open to remote, hybrid, and on-site opportunities.
            </p>
          </div>

          <div
            v-motion
            :initial="{ opacity: 0, y: 50 }"
            :visible-once="{ opacity: 1, y: 0, transition: { duration: 600, delay: 600 } }"
            class="flex flex-wrap gap-3 pt-4"
          >
            <span 
              v-for="tag in tags" 
              :key="tag"
              class="px-4 py-2 glass rounded-full text-sm text-cyan-400 border border-cyan-500/30 hover:bg-cyan-500/10 transition-colors"
            >
              {{ tag }}
            </span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const tags = [
  'Vue.js', 'Nuxt.js 3', 'Pinia', 'Vuex', 
  'Vue Router', 'Vuetify', 'Tailwind CSS', 'Bootstrap'
]
</script>
