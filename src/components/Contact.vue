<script setup>
defineProps({
  links: {
    type: Array,
    required: true,
  },
})
</script>

<template>
  <section class="section-card contact-section">
    <div class="section-heading">
      <p class="eyebrow">Contact</p>
      <h2>Let&apos;s connect</h2>
    </div>

    <p class="section-text">
      I&apos;m open to learning opportunities, collaboration, and conversations around full stack development, AI, and data.
    </p>

    <div class="contact-grid">
      <a
        v-for="link in links"
        :key="link.label"
        class="contact-card"
        :href="link.href"
        target="_blank"
        rel="noreferrer"
      >
        <span class="contact-label">{{ link.label }}</span>
        <span class="contact-value">{{ link.value }}</span>
      </a>
    </div>
  </section>
</template>
