<script setup>
defineProps({
  name: {
    type: String,
    required: true,
  },
  title: {
    type: String,
    required: true,
  },
  intro: {
    type: String,
    required: true,
  },
  image: {
    type: String,
    required: true,
  },
  cvUrl: {
    type: String,
    required: true,
  },
})

defineEmits(['view-projects'])
</script>

<template>
  <section class="hero-section section-card">
    <div class="hero-copy">
      <p class="eyebrow">Full Stack Journey</p>
      <h1>{{ name }}</h1>
      <p class="hero-title">{{ title }}</p>
      <p class="hero-intro">{{ intro }}</p>

      <div class="hero-actions">
        <button class="button button-primary" type="button" @click="$emit('view-projects')">
          View Projects
        </button>
        <a class="button button-secondary" :href="cvUrl" download>
          Download CV
        </a>
      </div>
    </div>

    <div class="hero-visual">
      <div class="hero-orbit hero-orbit-large" />
      <div class="hero-orbit hero-orbit-small" />
      <div class="profile-frame">
        <img :src="image" alt="Portrait placeholder for Mihlali Yono" />
      </div>
    </div>
  </section>
</template>
