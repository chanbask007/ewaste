<template>
  <section id="blog" class="py-20 bg-white border-t border-gray-100">
    <div class="container mx-auto px-4">
      <div class="text-center mb-16">
        <span class="text-green-600 font-semibold tracking-wide uppercase text-sm">Knowledge Hub</span>
        <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mt-2 mb-4">Latest Insights & Guides</h2>
        <p class="text-gray-600 max-w-2xl mx-auto">
          Learn how to maximize the value of your electronic scrap and ensure compliance with Indian e-waste regulations.
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        
        <NuxtLink 
          v-for="(post, index) in featuredPosts" 
          :key="index"
          :to="`/blog/${post.id}`"
          class="flex flex-col bg-white rounded-2xl shadow-sm hover:shadow-xl transition-all duration-300 border border-gray-100 overflow-hidden group"
        >
          <div 
            class="h-48 bg-gray-100 relative overflow-hidden bg-center bg-cover" 
            :class="post.image.startsWith('/') ? '' : post.image"
            :style="post.image.startsWith('/') ? { backgroundImage: `url(${post.image})` } : {}"
          >
            <div class="absolute inset-0 bg-black/10 group-hover:bg-black/0 transition-colors duration-500"></div>
            <!-- Icon Overlay (Only show if it's a placeholder class) -->
            <div v-if="!post.image.startsWith('/')" class="absolute inset-0 flex items-center justify-center text-white opacity-30">
              <svg class="w-16 h-16" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path></svg>
            </div>
            <div class="absolute top-4 left-4 bg-white/90 backdrop-blur-sm px-3 py-1 rounded-full text-xs font-bold text-green-700 uppercase">
              {{ post.category }}
            </div>
          </div>
          <div class="p-6 flex-1 flex flex-col">
            <div class="flex items-center text-xs text-gray-400 mb-3 space-x-2">
              <span>{{ post.date }}</span>
              <span>•</span>
              <span>{{ post.readTime }}</span>
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-3 group-hover:text-green-600 transition-colors line-clamp-2">
              {{ post.title }}
            </h3>
            <p class="text-gray-600 text-sm mb-4 flex-1 line-clamp-3">
              {{ post.excerpt }}
            </p>
            <span class="inline-flex items-center text-green-600 font-semibold hover:text-green-800 transition-colors mt-auto">
              Read Article <svg class="w-4 h-4 ml-1" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"></path></svg>
            </span>
          </div>
        </NuxtLink>

      </div>

      <div class="mt-12 text-center">
        <NuxtLink to="/blog" class="border-2 border-green-600 text-green-600 hover:bg-green-600 hover:text-white px-8 py-3 rounded-lg font-bold transition-all duration-300">
          View All 10 Articles
        </NuxtLink>
      </div>
    </div>
  </section>
</template>

<script setup>
import { blogs } from '~/utils/blogData'

// Select 3 specific posts to feature on the homepage
const featuredIds = [
  'how-to-sell-old-laptops-bulk',
  'hazards-of-informal-ewaste-recycling',
  'heavy-machinery-scrap-disposal'
]

const featuredPosts = blogs.filter(b => featuredIds.includes(b.id))
</script>