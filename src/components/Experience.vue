<script setup>
defineProps({
  experience: {
    type: Array,
    required: true,
  },
})
</script>

<template>
  <section class="section-card">
    <div class="section-heading">
      <p class="eyebrow">Experience</p>
      <h2>Learning journey and practical experience</h2>
    </div>

    <div class="experience-list">
      <article v-for="item in experience" :key="item.role" class="experience-card">
        <div class="experience-header">
          <div>
            <h3>{{ item.role }}</h3>
            <p class="experience-company">{{ item.company }}</p>
          </div>
          <p class="experience-period">{{ item.period }}</p>
        </div>

        <ul class="experience-points">
          <li v-for="point in item.points" :key="point">
            {{ point }}
          </li>
        </ul>
      </article>
    </div>
  </section>
</template>
