<template>
  <div 
    ref="cursor" 
    class="custom-cursor"
    :class="{ hover: isHovering }"
  ></div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const cursor = ref(null)
const isHovering = ref(false)

let mouseX = 0
let mouseY = 0
let cursorX = 0
let cursorY = 0

const updateCursor = () => {
  cursorX += (mouseX - cursorX) * 0.15
  cursorY += (mouseY - cursorY) * 0.15
  
  if (cursor.value) {
    cursor.value.style.transform = `translate(${cursorX - 10}px, ${cursorY - 10}px)`
  }
  
  requestAnimationFrame(updateCursor)
}

const handleMouseMove = (e) => {
  mouseX = e.clientX
  mouseY = e.clientY
}

const handleMouseEnter = () => {
  isHovering.value = true
}

const handleMouseLeave = () => {
  isHovering.value = false
}

onMounted(() => {
  document.addEventListener('mousemove', handleMouseMove)
  
  // Add hover effect to interactive elements
  const interactiveElements = document.querySelectorAll('a, button, .magnetic')
  interactiveElements.forEach(el => {
    el.addEventListener('mouseenter', handleMouseEnter)
    el.addEventListener('mouseleave', handleMouseLeave)
  })
  
  updateCursor()
})

onUnmounted(() => {
  document.removeEventListener('mousemove', handleMouseMove)
})
</script>
