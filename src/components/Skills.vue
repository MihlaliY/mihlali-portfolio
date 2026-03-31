<script setup>
defineProps({
  groups: {
    type: Array,
    required: true,
  },
  focus: {
    type: String,
    required: true,
  },
})
</script>

<template>
  <section class="section-card">
    <div class="section-heading">
      <p class="eyebrow">Skills</p>
      <h2>Building a balanced full stack foundation</h2>
    </div>

    <div class="skills-grid">
      <article v-for="group in groups" :key="group.title" class="info-card">
        <h3>{{ group.title }}</h3>
        <p>{{ group.description }}</p>
        <ul class="tag-list">
          <li v-for="item in group.items" :key="item">{{ item }}</li>
        </ul>
      </article>
    </div>

    <div class="focus-card">
      <p class="eyebrow">Current Focus</p>
      <p>{{ focus }}</p>
    </div>
  </section>
</template>
