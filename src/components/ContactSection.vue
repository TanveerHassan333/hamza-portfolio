<template>
  <section id="contact" class="py-32 relative">
    <div class="container mx-auto px-6">
      <div
        v-motion
        :initial="{ opacity: 0, y: 50 }"
        :visible-once="{ opacity: 1, y: 0, transition: { duration: 600 } }"
        class="text-center mb-16"
      >
        <p class="text-cyan-400 font-mono text-sm tracking-widest mb-2">GET IN TOUCH</p>
        <h2 class="text-5xl md:text-6xl font-display text-gradient">
          Let's Work Together
        </h2>
        <p class="text-gray-400 mt-4 max-w-2xl mx-auto">
          Have a project in mind? Let's create something amazing together.
        </p>
      </div>

      <div class="max-w-4xl mx-auto grid md:grid-cols-2 gap-12">
        <!-- Contact Form -->
        <div
          v-motion
          :initial="{ opacity: 0, x: -50 }"
          :visible-once="{ opacity: 1, x: 0, transition: { duration: 600, delay: 200 } }"
        >
          <form @submit.prevent="handleSubmit" class="space-y-6">
            <div>
              <label for="name" class="block text-sm font-mono text-cyan-400 mb-2">Name</label>
              <input
                id="name"
                v-model="form.name"
                type="text"
                required
                class="w-full px-4 py-3 glass rounded-lg focus:outline-none focus:ring-2 focus:ring-cyan-500 bg-dark-800 text-gray-100 transition-all"
                placeholder="John Doe"
              />
            </div>

            <div>
              <label for="email" class="block text-sm font-mono text-cyan-400 mb-2">Email</label>
              <input
                id="email"
                v-model="form.email"
                type="email"
                required
                class="w-full px-4 py-3 glass rounded-lg focus:outline-none focus:ring-2 focus:ring-cyan-500 bg-dark-800 text-gray-100 transition-all"
                placeholder="john@example.com"
              />
            </div>

            <div>
              <label for="message" class="block text-sm font-mono text-cyan-400 mb-2">Message</label>
              <textarea
                id="message"
                v-model="form.message"
                required
                rows="5"
                class="w-full px-4 py-3 glass rounded-lg focus:outline-none focus:ring-2 focus:ring-cyan-500 bg-dark-800 text-gray-100 transition-all resize-none"
                placeholder="Tell me about your project..."
              ></textarea>
            </div>

            <button
              type="submit"
              class="w-full magnetic px-8 py-4 bg-cyan-500 hover:bg-cyan-600 text-dark-900 font-bold rounded-lg transition-all hover:scale-105 hover:shadow-[0_0_30px_rgba(0,240,255,0.5)]"
            >
              Send Message
            </button>
          </form>
        </div>

        <!-- Contact Info & Social -->
        <div
          v-motion
          :initial="{ opacity: 0, x: 50 }"
          :visible-once="{ opacity: 1, x: 0, transition: { duration: 600, delay: 400 } }"
          class="space-y-8"
        >
          <!-- Contact Cards -->
          <div class="space-y-4">
            <a
              v-for="contact in contacts"
              :key="contact.label"
              :href="contact.href"
              class="flex items-center gap-4 glass rounded-xl p-4 hover:bg-white/10 transition-all group glow-card"
            >
              <div class="w-12 h-12 rounded-lg bg-cyan-500/20 flex items-center justify-center text-cyan-400 group-hover:scale-110 transition-transform">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" v-html="contact.icon"></svg>
              </div>
              <div>
                <p class="text-xs text-gray-500 font-mono">{{ contact.label }}</p>
                <p class="text-gray-300">{{ contact.value }}</p>
              </div>
            </a>
          </div>

          <!-- Social Links -->
          <div class="glass rounded-xl p-6">
            <h3 class="text-lg font-display text-cyan-400 mb-4">Follow Me</h3>
            <div class="flex gap-4">
              <a
                v-for="social in socials"
                :key="social.name"
                :href="social.href"
                target="_blank"
                rel="noopener noreferrer"
                class="w-12 h-12 glass rounded-lg flex items-center justify-center text-gray-400 hover:text-cyan-400 hover:bg-cyan-500/10 transition-all magnetic group"
                :aria-label="social.name"
              >
                <svg class="w-5 h-5 group-hover:scale-110 transition-transform" fill="currentColor" viewBox="0 0 24 24" v-html="social.icon"></svg>
              </a>
            </div>
          </div>

          <!-- Availability Badge -->
          <div class="glass rounded-xl p-6 border-l-4 border-cyan-500">
            <div class="flex items-center gap-3">
              <div class="w-3 h-3 bg-cyan-500 rounded-full animate-pulse"></div>
              <div>
                <p class="text-cyan-400 font-mono text-sm">Available for Freelance</p>
                <p class="text-gray-400 text-xs mt-1">Open to new opportunities</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Footer -->
    <div class="container mx-auto px-6 mt-24 pt-8 border-t border-white/10">
      <div class="flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-gray-500">
        <p>&copy; 2024 Hamza Anjum. All rights reserved.</p>
        <p class="font-mono">Designed & Built with 💙 using Vue.js</p>
      </div>
    </div>
  </section>
</template>

<script setup>
import { reactive } from 'vue'

const form = reactive({
  name: '',
  email: '',
  message: '',
})

const contacts = [
  {
    label: 'Email',
    value: 'hamzaanjum723@gmail.com',
    href: 'mailto:hamzaanjum723@gmail.com',
    icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>',
  },
  {
    label: 'Phone',
    value: '+92 318 4264032',
    href: 'tel:+923184264032',
    icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>',
  },
  {
    label: 'Location',
    value: 'Islamabad, Pakistan',
    href: '#',
    icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>',
  },
]

const socials = [
  { 
    name: 'LinkedIn', 
    href: 'https://linkedin.com/in/hamza-anjum', 
    icon: '<path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>'
  },
  { 
    name: 'GitHub', 
    href: 'https://github.com/hamzaanjum', 
    icon: '<path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/>'
  },
  { 
    name: 'Twitter', 
    href: 'https://twitter.com', 
    icon: '<path d="M23.953 4.57a10 10 0 01-2.825.775 4.958 4.958 0 002.163-2.723c-.951.555-2.005.959-3.127 1.184a4.92 4.92 0 00-8.384 4.482C7.69 8.095 4.067 6.13 1.64 3.162a4.822 4.822 0 00-.666 2.475c0 1.71.87 3.213 2.188 4.096a4.904 4.904 0 01-2.228-.616v.06a4.923 4.923 0 003.946 4.827 4.996 4.996 0 01-2.212.085 4.936 4.936 0 004.604 3.417 9.867 9.867 0 01-6.102 2.105c-.39 0-.779-.023-1.17-.067a13.995 13.995 0 007.557 2.209c9.053 0 13.998-7.496 13.998-13.985 0-.21 0-.42-.015-.63A9.935 9.935 0 0024 4.59z"/>'
  },
  { 
    name: 'Email', 
    href: 'mailto:hamzaanjum723@gmail.com', 
    icon: '<path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" fill="none" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>'
  },
]

const handleSubmit = () => {
  console.log('Form submitted:', form)
  alert('Message sent! (This is a demo)')
  // Reset form
  form.name = ''
  form.email = ''
  form.message = ''
}
</script>
