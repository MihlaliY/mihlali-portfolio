<script setup>
defineProps({
  projects: {
    type: Array,
    required: true,
  },
})
</script>

<template>
  <section class="section-card">
    <div class="section-heading">
      <p class="eyebrow">Projects</p>
      <h2>Selected work and learning builds</h2>
    </div>

    <div class="projects-grid">
      <article v-for="project in projects" :key="project.title" class="project-card">
        <div class="project-content">
          <h3>{{ project.title }}</h3>
          <p>{{ project.description }}</p>

          <ul class="tag-list">
            <li v-for="item in project.tech" :key="item">{{ item }}</li>
          </ul>
        </div>

        <div class="project-actions">
          <a class="button button-secondary" :href="project.githubUrl" target="_blank" rel="noreferrer">
            GitHub
          </a>
          <a class="button button-primary" :href="project.liveUrl" target="_blank" rel="noreferrer">
            Live Demo
          </a>
        </div>
      </article>
    </div>
  </section>
</template>
