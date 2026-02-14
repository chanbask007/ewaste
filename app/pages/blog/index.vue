<template>
  <div class="pt-10 pb-20 container mx-auto px-4">
    <div class="text-center mb-16">
      <h1 class="text-4xl md:text-5xl font-bold text-gray-900 mb-6">E-Waste Knowledge Hub</h1>
      <p class="text-gray-600 max-w-2xl mx-auto text-lg">
        Expert insights on recycling, compliance, and asset value recovery for Indian businesses and households.
      </p>
    </div>

    <!-- Blog Grid -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
      <NuxtLink 
        v-for="(post, index) in blogs" 
        :key="index"
        :to="`/blog/${post.id}`"
        class="flex flex-col bg-white rounded-2xl shadow-sm hover:shadow-xl transition-all duration-300 border border-gray-100 overflow-hidden group"
      >
        <div 
          class="h-56 bg-gray-100 relative overflow-hidden bg-center bg-cover" 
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
          <h3 class="text-xl font-bold text-gray-900 mb-3 group-hover:text-green-600 transition-colors">
            {{ post.title }}
          </h3>
          <p class="text-gray-600 text-sm mb-4 flex-1">
            {{ post.excerpt }}
          </p>
          <span class="inline-flex items-center text-green-600 font-semibold hover:text-green-800 transition-colors mt-auto">
            Read Article <svg class="w-4 h-4 ml-1" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"></path></svg>
          </span>
        </div>
      </NuxtLink>
    </div>
  </div>
</template>

<script setup>
import { blogs } from '~/utils/blogData'
import { useHead } from '#imports'

useHead({
  title: 'MahaEwaste Blog - E-Waste Recycling Insights & Guides',
  meta: [
    { name: 'description', content: 'Read our latest articles on e-waste management in Pune and Mumbai, EPR compliance, and corporate asset disposal guides.' }
  ]
})
</script>
