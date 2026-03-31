<script setup>
import { computed, onMounted, ref, watch } from 'vue'
import meImage from './assets/me.jpg'
import Hero from './components/Hero.vue'
import About from './components/About.vue'
import Skills from './components/Skills.vue'
import Projects from './components/Projects.vue'
import Experience from './components/Experience.vue'
import Contact from './components/Contact.vue'

const THEME_KEY = 'mihlali-theme'
const theme = ref('dark')

const sections = [
  { id: 'about', label: 'About' },
  { id: 'skills', label: 'Skills' },
  { id: 'projects', label: 'Projects' },
  { id: 'experience', label: 'Experience' },
  { id: 'contact', label: 'Contact' },
]

const hero = {
  name: 'Mihlali Yono',
  title: 'Aspiring Full Stack Developer',
  intro: 'Currently in a full stack development learnership with Shaper',
  image: meImage,
  cvUrl: '/Mihlali-Yono-CV.pdf',
}

const aboutText =
  'I transitioned from a Biology background into tech. I am currently part of a full stack development learnership with Shaper, where I am building skills in both frontend and backend development. I am passionate about growing in AI and software development.'

const skillGroups = [
  {
    title: 'Frontend',
    description: 'Building responsive interfaces with a strong focus on layout, interaction, and clean UI patterns.',
    items: ['HTML', 'CSS', 'JavaScript', 'Vue'],
  },
  {
    title: 'Backend',
    description: 'Backend stack in progress as I continue strengthening server-side and database fundamentals.',
    items: ['Placeholder'],
  },
  {
    title: 'Tools',
    description: 'Daily tools I use for version control, editing, collaboration, and productivity.',
    items: ['Git', 'GitHub', 'VS Code', 'Excel'],
  },
]

const focus =
  'I am currently focusing on full stack development while exploring AI and data analytics.'

const projects = [
  {
    title: 'Developer Portfolio',
    description: 'A personal portfolio focused on clean storytelling, responsive design, and a polished developer brand.',
    tech: ['Vue 3', 'Vite', 'CSS'],
    githubUrl: 'https://github.com/your-username/developer-portfolio',
    liveUrl: 'https://your-live-demo.com',
  },
  {
    title: 'Task Flow Dashboard',
    description: 'A productivity dashboard concept for managing daily tasks, priorities, and progress in one place.',
    tech: ['JavaScript', 'Vue', 'Local Storage'],
    githubUrl: 'https://github.com/your-username/task-flow-dashboard',
    liveUrl: 'https://your-live-demo.com/task-flow',
  },
  {
    title: 'AI Notes Explorer',
    description: 'An interface idea for organizing learning notes, prompts, and insights while exploring AI tools.',
    tech: ['Vue', 'CSS Grid', 'APIs'],
    githubUrl: 'https://github.com/your-username/ai-notes-explorer',
    liveUrl: 'https://your-live-demo.com/ai-notes',
  },
  {
    title: 'Data Insights Tracker',
    description: 'A lightweight analytics project concept for turning simple datasets into readable visual summaries.',
    tech: ['JavaScript', 'Charts', 'Data Analysis'],
    githubUrl: 'https://github.com/your-username/data-insights-tracker',
    liveUrl: 'https://your-live-demo.com/data-insights',
  },
]

const experience = [
  {
    role: 'Full Stack Junior Developer',
    company: 'Shaper Learnership',
    period: 'Current',
    points: [
      'Participating in a structured full stack development program.',
      'Building skills in frontend and backend development.',
      'Working with tools like JavaScript, Git, and modern frameworks.',
    ],
  },
  {
    role: 'Software Development Learner',
    company: 'Training',
    period: 'Completed',
    points: [
      'Completed training in HTML, CSS, JavaScript, and React.',
      'Built foundational web development projects.',
      'Developed problem-solving and debugging skills.',
    ],
  },
  {
    role: 'AI Training',
    company: 'Data Analytics',
    period: 'Completed',
    points: [
      'Gained foundational knowledge in AI concepts and data analysis.',
      'Learned how to work with and interpret data.',
      'Developed interest in AI-driven solutions.',
    ],
  },
  {
    role: 'Resident Assistant',
    company: 'Leadership & Teamwork',
    period: 'Experience',
    points: [
      'Supported and mentored first-year students.',
      'Worked in a structured leadership team.',
      'Developed communication, teamwork, and conflict-resolution skills.',
    ],
  },
]

const contactLinks = [
  {
    label: 'Email',
    value: 'mihlali.yono@example.com',
    href: 'mailto:mihlali.yono@example.com',
  },
  {
    label: 'GitHub',
    value: 'github.com/your-username',
    href: 'https://github.com/your-username',
  },
  {
    label: 'LinkedIn',
    value: 'linkedin.com/in/your-profile',
    href: 'https://linkedin.com/in/your-profile',
  },
]

const themeLabel = computed(() =>
  theme.value === 'dark' ? 'Switch to light mode' : 'Switch to dark mode',
)

function applyTheme(value) {
  document.documentElement.setAttribute('data-theme', value)
}

function toggleTheme() {
  theme.value = theme.value === 'dark' ? 'light' : 'dark'
}

function scrollToSection(id) {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

onMounted(() => {
  const savedTheme = localStorage.getItem(THEME_KEY)
  if (savedTheme === 'light' || savedTheme === 'dark') {
    theme.value = savedTheme
  }
  applyTheme(theme.value)
})

watch(theme, (value) => {
  applyTheme(value)
  localStorage.setItem(THEME_KEY, value)
})
</script>

<template>
  <div class="site-shell">
    <div class="site-glow site-glow-left" />
    <div class="site-glow site-glow-right" />

    <header class="topbar">
      <a class="brand" href="#home">MY</a>

      <nav class="nav">
        <button
          v-for="section in sections"
          :key="section.id"
          class="nav-link"
          type="button"
          @click="scrollToSection(section.id)"
        >
          {{ section.label }}
        </button>
      </nav>

      <button
        class="theme-toggle"
        type="button"
        :aria-label="themeLabel"
        @click="toggleTheme"
      >
        <span>{{ theme === 'dark' ? 'Dark' : 'Light' }}</span>
        <span class="theme-toggle-track">
          <span class="theme-toggle-thumb" />
        </span>
      </button>
    </header>

    <main>
      <Hero
        id="home"
        :name="hero.name"
        :title="hero.title"
        :intro="hero.intro"
        :image="hero.image"
        :cv-url="hero.cvUrl"
        @view-projects="scrollToSection('projects')"
      />

      <About id="about" :text="aboutText" />

      <Skills id="skills" :groups="skillGroups" :focus="focus" />

      <Projects id="projects" :projects="projects" />

      <Experience id="experience" :experience="experience" />

      <Contact id="contact" :links="contactLinks" />
    </main>
  </div>
</template>
