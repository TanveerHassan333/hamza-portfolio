# 🌌 Dark Cinematic Portfolio

A stunning, dark-themed personal portfolio website built with Vue.js 3, Tailwind CSS, and immersive animations. Features a futuristic electric cyan aesthetic with particle effects, smooth scrolling, and 3D card interactions.

## ✨ Features

- **Dark Aesthetic**: Deep blacks with electric cyan accents (#00f0ff, #0077ff)
- **Immersive Animations**: GSAP-powered scroll animations and entrance effects
- **3D Card Tilt**: Interactive project cards with VanillaTilt.js
- **Custom Cursor**: Magnetic cursor effect with hover states
- **Smooth Scrolling**: Buttery smooth page scroll using Lenis
- **Particle Background**: Animated canvas particle system in hero section
- **Glassmorphism**: Modern glass-effect cards with blur and transparency
- **Fully Responsive**: Mobile-first design with breakpoints for all devices
- **Performance Optimized**: Lazy loading and code splitting

## 🎨 Design Tokens

### Colors
- **Base**: `#050508`, `#0a0a0f` (deep blacks)
- **Accent**: `#00f0ff` (electric cyan), `#0077ff` (blue)
- **Text**: Gray scale from `#9ca3af` to `#f3f4f6`

### Typography
- **Display**: Bebas Neue (headings)
- **Body**: DM Sans (paragraphs)
- **Mono**: JetBrains Mono (code/labels)

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ and npm/yarn/pnpm

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 📁 Project Structure

```
├── src/
│   ├── components/
│   │   ├── Navbar.vue           # Sticky navbar with blur effect
│   │   ├── CustomCursor.vue     # Magnetic cursor component
│   │   ├── HeroSection.vue      # Full-screen hero with particles
│   │   ├── AboutSection.vue     # Split layout with photo + bio
│   │   ├── SkillsSection.vue    # Animated skill bars
│   │   ├── ProjectsSection.vue  # 3D tilt project cards
│   │   ├── ExperienceSection.vue # Vertical timeline
│   │   └── ContactSection.vue   # Contact form + social links
│   ├── views/
│   │   └── Home.vue             # Main page layout
│   ├── router/
│   │   └── index.js             # Vue Router config
│   ├── App.vue                  # Root component with Lenis
│   ├── main.js                  # App entry point
│   └── style.css                # Global styles + Tailwind
├── index.html                   # HTML entry with Google Fonts
├── tailwind.config.js           # Custom theme tokens
├── vite.config.js               # Vite configuration
└── package.json                 # Dependencies
```

## 🎯 Sections

1. **Hero**: Animated name reveal, particle background, scroll indicator
2. **About**: Photo with glowing border, bio text, tech tags
3. **Skills**: Categorized skill bars with percentage animations
4. **Projects**: Grid of project cards with 3D tilt, hover glow, tech badges
5. **Experience**: Vertical timeline with scroll-triggered reveals
6. **Contact**: Form + contact info cards + social links + availability badge

## 🛠️ Tech Stack

- **Framework**: Vue 3 (Composition API with `<script setup>`)
- **Styling**: Tailwind CSS + Custom CSS
- **Animations**: @vueuse/motion, GSAP (optional), CSS keyframes
- **Smooth Scroll**: Lenis
- **3D Effects**: VanillaTilt.js
- **Build Tool**: Vite
- **Router**: Vue Router

## 🎨 Customization

### Update Personal Info

1. **Hero Section** (`HeroSection.vue`):
   - Change `YOUR NAME` to your actual name
   - Update subtitle text

2. **About Section** (`AboutSection.vue`):
   - Replace profile image URL
   - Update bio paragraphs
   - Modify tech tags

3. **Projects** (`ProjectsSection.vue`):
   - Update project objects with your work
   - Replace image URLs
   - Add live/code links

4. **Experience** (`ExperienceSection.vue`):
   - Update timeline items with your career history

5. **Contact** (`ContactSection.vue`):
   - Update email, location, social links
   - Connect form to backend/service (e.g., Formspree, EmailJS)

### Change Accent Color

Edit `tailwind.config.js`:

```js
colors: {
  cyan: {
    400: '#a855f7', // Change to purple
    500: '#9333ea',
    600: '#7c3aed',
  },
}
```

Update `style.css` glow effects to match.

## 🌐 Deployment

### Vercel
```bash
npm run build
# Deploy dist/ folder
```

### Netlify
```bash
npm run build
# Deploy dist/ folder
```

### GitHub Pages
```bash
npm run build
# Push dist/ to gh-pages branch
```

## 📝 License

MIT License - feel free to use this for your own portfolio!

## 🙏 Credits

- Design inspiration: Awwwards, Dribbble
- Fonts: Google Fonts
- Images: Unsplash (replace with your own)

---

**Built with 💙 by [Your Name]**
