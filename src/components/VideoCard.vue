<script setup>
defineProps({
  project: {
    type: Object,
    required: true
  },
  featured: {
    type: Boolean,
    default: false
  }
})
</script>

<template>
  <div class="video-card" :class="{ 'featured-card': featured }">
    <div class="video-wrapper">
      <iframe
        :src="`https://www.youtube.com/embed/${project.videoId}`"
        title="YouTube video player"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
        allowfullscreen
      ></iframe>
    </div>
    <div class="video-info">
      <h3 class="video-title">{{ project.title }}</h3>
      <div class="video-meta">
        <span class="video-genre">{{ project.genre }}</span>
      </div>
      <p class="video-description">{{ project.description }}</p>
    </div>
  </div>
</template>

<style scoped>
.featured-card {
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.3);
}

.featured-card :deep(.video-title) {
  color: #ffffff;
}

.featured-card :deep(.video-description) {
  color: rgba(255, 255, 255, 0.95);
}

.featured-card :deep(.video-genre) {
  background: rgba(255, 255, 255, 0.25);
  color: #ffffff;
}
</style>
