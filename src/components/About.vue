<script setup>
defineProps({
  text: {
    type: String,
    required: true,
  },
})
</script>

<template>
  <section class="section-card">
    <div class="section-heading">
      <p class="eyebrow">About</p>
      <h2>Growing from science into software</h2>
    </div>

    <p class="section-text">
      {{ text }}
    </p>
  </section>
</template>
