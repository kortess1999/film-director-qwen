<script setup>
import VideoCard from './VideoCard.vue'

const featuredProject = {
  title: 'Family Ties',
  genre: 'Short, Comedy, Action',
  description: 'A young man struggles to keep his sanity with his grumpy disabled father when two burglars barge into his house. This short film is my first serious-level work and my diploma project, shot in September 2023. The main challenge was to efficiently plan the production for a 2-day shoot with a tiny budget.',
  videoId: 'jfU8si3TMB8'
}

const studentProjects = [
  {
    title: 'Lily of the Valley',
    genre: 'Thriller',
    description: 'Lost in an unfamiliar place at night, Lily attempts to find her way out when two drunk guys start to chase her, claiming they want to "help".',
    videoId: '_hWwcaaY6Bw'
  },
  {
    title: 'Hidden Dangers',
    genre: 'Documentary',
    description: 'The artist Ary Jeepie tells about her passion for drawing and the experience of scam attacks.',
    videoId: '1gNtgPeH0_s'
  },
  {
    title: 'LXVE',
    genre: 'Drama',
    description: 'Having recovered from the car accident, Ellie-Rose finds out about her husband Evan\'s betrayal and her best friend.',
    videoId: 'VprncHJTDzU'
  },
  {
    title: 'A Friend',
    genre: 'Thriller, Horror',
    description: 'Professor Oxtorn meets lonely Jerry in his class and discovers his student has a mysterious friend.',
    videoId: 'OIjUGBhlRZ4'
  },
  {
    title: 'Wingman Wallets',
    genre: 'Commercial',
    description: 'Commercial reel for Wingman Wallets brand.',
    videoId: '3XP-oUZSKeg'
  }
]
</script>

<template>
  <section id="portfolio" class="section">
    <div class="container">
      <h2 class="section-title">Portfolio</h2>

      <!-- Featured Project -->
      <div class="featured-project">
        <VideoCard :project="featuredProject" :featured="true" />
      </div>

      <!-- Student Projects -->
      <h2 class="section-title" style="margin-top: 80px;">Student Projects</h2>
      <div class="portfolio-grid">
        <VideoCard
          v-for="(project, index) in studentProjects"
          :key="index"
          :project="project"
        />
      </div>
    </div>
  </section>
</template>
