<template>
  <section id="experience" class="py-32 relative">
    <div class="container mx-auto px-6">
      <div
        v-motion
        :initial="{ opacity: 0, y: 50 }"
        :visible-once="{ opacity: 1, y: 0, transition: { duration: 600 } }"
        class="text-center mb-16"
      >
        <p class="text-cyan-400 font-mono text-sm tracking-widest mb-2">JOURNEY</p>
        <h2 class="text-5xl md:text-6xl font-display text-gradient">
          Experience Timeline
        </h2>
      </div>

      <div class="max-w-4xl mx-auto relative">
        <!-- Timeline Line -->
        <div class="absolute left-8 md:left-1/2 top-0 bottom-0 w-0.5 bg-gradient-to-b from-cyan-500 via-cyan-600 to-transparent"></div>

        <div class="space-y-12">
          <div
            v-for="(item, index) in timeline"
            :key="index"
            v-motion
            :initial="{ opacity: 0, x: index % 2 === 0 ? -50 : 50 }"
            :visible-once="{ 
              opacity: 1, 
              x: 0, 
              transition: { duration: 600, delay: index * 150 } 
            }"
            class="relative"
            :class="index % 2 === 0 ? 'md:pr-1/2' : 'md:pl-1/2 md:ml-auto'"
          >
            <!-- Timeline Dot -->
            <div 
              class="absolute left-8 md:left-1/2 w-4 h-4 bg-cyan-500 rounded-full -translate-x-1/2 ring-4 ring-dark-900 z-10"
              :class="{ 'animate-pulse': index === 0 }"
            ></div>

            <!-- Content Card -->
            <div class="ml-20 md:ml-0 glass rounded-2xl p-6 hover:bg-white/10 transition-all group glow-card">
              <div class="flex items-start justify-between mb-4">
                <div>
                  <h3 class="text-xl font-display text-cyan-400 group-hover:text-cyan-300 transition-colors">
                    {{ item.title }}
                  </h3>
                  <p class="text-gray-400 text-sm">{{ item.company }}</p>
                </div>
                <span class="text-xs font-mono text-cyan-500 bg-cyan-500/10 px-3 py-1 rounded-full whitespace-nowrap">
                  {{ item.period }}
                </span>
              </div>

              <p class="text-gray-400 text-sm leading-relaxed mb-4">
                {{ item.description }}
              </p>

              <div class="flex flex-wrap gap-2">
                <span 
                  v-for="tech in item.technologies" 
                  :key="tech"
                  class="text-xs text-cyan-400 font-mono"
                >
                  #{{ tech }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const timeline = [
  {
    title: 'Frontend Vue.js Developer',
    company: 'Alphinex Solution',
    period: 'Dec 2024 - Present',
    description: 'Contributing to development of multiple projects including Alphinex Solution\'s website, Handithowr, Dermafyne, and IYLOJA. Collaborating with cross-functional teams to design intuitive user interfaces using Vue.js, Tailwind CSS, and Pinia. Actively participating in code reviews and following Agile methodologies.',
    technologies: ['Vue.js', 'Tailwind CSS', 'Pinia', 'Agile', 'Code Reviews'],
  },
  {
    title: 'Frontend Vue.js Developer',
    company: 'Open Testing Service',
    period: 'Jan 2024 - Oct 2024',
    description: 'Worked on Publish Jobs, a job-related application utilizing Vue.js, Vuetify, and Pinia. Collaborated with dynamic team to create responsive and user-friendly interfaces while implementing efficient state management solutions. Enhanced application functionality and user experience.',
    technologies: ['Vue.js', 'Vuetify', 'Pinia', 'State Management', 'Agile'],
  },
  {
    title: 'Frontend Vue.js Developer',
    company: 'Freelance Project',
    period: 'Sep 2023 - Jan 2024',
    description: 'Developed a medical-based application focused on booking appointments and ordering medicines. Created responsive and user-friendly interfaces using Vue.js, Vuetify, and Pinia. Collaborated closely with clients to gather requirements and conducted thorough testing.',
    technologies: ['Vue.js', 'Vuetify', 'Pinia', 'Client Collaboration', 'Testing'],
  },
  {
    title: 'Frontend Developer',
    company: 'Uzair Tech',
    period: 'Feb 2022 - Jun 2023',
    description: 'Started professional journey mastering foundational web technologies including HTML and CSS. Developed responsive and visually appealing user interfaces for various projects, applying best practices in web design and accessibility.',
    technologies: ['HTML', 'CSS', 'JavaScript', 'Web Design', 'Accessibility'],
  },
  {
    title: 'Bachelor in Computer Science',
    company: 'Kohat University of Science & Technology',
    period: 'Sep 2019 - Jun 2023',
    description: 'Developed strong foundation in programming, algorithms, and software development. Coursework included data structures, web development, and database management. Gained hands-on experience in various programming languages and technologies.',
    technologies: ['Programming', 'Algorithms', 'Web Dev', 'Database', 'Problem Solving'],
  },
]
</script>
