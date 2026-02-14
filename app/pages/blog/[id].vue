<template>
  <div class="pt-10 pb-20 container mx-auto px-4">
    <!-- Breadcrumb -->
    <nav class="flex mb-8 text-sm text-gray-500">
      <a href="/" class="hover:text-green-600">Home</a>
      <span class="mx-2">/</span>
      <span class="text-gray-900 font-semibold">{{ blog.title }}</span>
    </nav>

    <article class="max-w-4xl mx-auto">
      <!-- Header -->
      <header class="mb-10 text-center">
        <div class="inline-block bg-green-100 text-green-800 text-xs px-3 py-1 rounded-full font-bold mb-4 uppercase tracking-wide">
          {{ blog.category }}
        </div>
        <h1 class="text-4xl md:text-5xl font-extrabold text-gray-900 mb-6 leading-tight">
          {{ blog.title }}
        </h1>
        <div class="flex items-center justify-center text-gray-500 text-sm space-x-4">
          <span class="flex items-center">
            <svg class="w-4 h-4 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg>
            {{ blog.date }}
          </span>
          <span>•</span>
          <span class="flex items-center">
            <svg class="w-4 h-4 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
            {{ blog.readTime }}
          </span>
        </div>
      </header>

      <!-- Featured Image -->
      <div 
        class="w-full h-[500px] rounded-2xl mb-12 relative overflow-hidden shadow-lg bg-center bg-cover" 
        :class="blog.image.startsWith('/') ? '' : blog.image"
        :style="blog.image.startsWith('/') ? { backgroundImage: `url(${blog.image})` } : {}"
      >
         <div class="absolute inset-0 bg-black/10"></div>
         <!-- Pattern or Icon (Only show if it's a placeholder class) -->
         <div v-if="!blog.image.startsWith('/')" class="absolute inset-0 flex items-center justify-center opacity-30">
            <svg class="w-32 h-32 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1" d="M19 20H5a2 2 0 01-2-2V6a2 2 0 012-2h10a2 2 0 012 2v1m2 13a2 2 0 01-2-2V7m2 13a2 2 0 002-2V9a2 2 0 00-2-2h-2m-4-3H9M7 16h6M7 8h6v4H7V8z"></path></svg>
         </div>
      </div>

      <!-- Caption -->
      <p v-if="blog.caption" class="text-center text-sm text-gray-500 italic -mt-8 mb-12">
        {{ blog.caption }}
      </p>

      <!-- Content -->
      <div class="prose prose-lg prose-green mx-auto text-gray-700" v-html="blog.content"></div>

      <!-- CTA Footer -->
      <div class="mt-16 bg-gray-50 rounded-2xl p-8 border border-gray-100 text-center">
        <h3 class="text-2xl font-bold text-gray-900 mb-4">Ready to Recycle?</h3>
        <p class="text-gray-600 mb-6">Join 500+ businesses in Maharashtra who trust MahaEwaste.</p>
        <a href="/#contact" class="inline-block bg-green-600 text-white px-8 py-3 rounded-lg font-bold hover:bg-green-700 transition-colors shadow-lg">
          Schedule a Free Pickup
        </a>
      </div>
    </article>
  </div>
</template>

<script setup>
import { useRoute, useHead } from '#imports'
import { blogs } from '~/utils/blogData'

const route = useRoute()
const blogId = route.params.id

// Simple lookup. In a real app, this might be an API call or useContent
const blog = blogs.find(b => b.id === blogId) || {
  title: 'Blog Post Not Found',
  category: 'Error',
  date: '',
  readTime: '',
  content: '<p>Sorry, the article you are looking for does not exist.</p>'
}

useHead({
  title: `${blog.title} | MahaEwaste Blog`,
  meta: [
    { name: 'description', content: blog.excerpt },
    { property: 'og:title', content: blog.title },
    { property: 'og:description', content: blog.excerpt },
    { property: 'og:image', content: `https://mahaewaste.com${blog.image}` },
    { property: 'og:type', content: 'article' },
    { name: 'twitter:card', content: 'summary_large_image' }
  ],
  script: [
    {
      type: 'application/ld+json',
      children: JSON.stringify({
        "@context": "https://schema.org",
        "@type": "BlogPosting",
        "headline": blog.title,
        "image": `https://mahaewaste.com${blog.image}`,
        "author": {
          "@type": "Organization",
          "name": "MahaEwaste"
        },
        "publisher": {
          "@type": "Organization",
          "name": "MahaEwaste",
          "logo": {
            "@type": "ImageObject",
            "url": "https://mahaewaste.com/logo.png"
          }
        },
        "datePublished": "2026-01-05", // Ideally this should be dynamic from blog.date
        "description": blog.excerpt
      })
    }
  ]
})
</script>

<style>
/* Typography improvements for the blog content */
.prose h2 {
  color: #111827;
  font-weight: 800;
  margin-top: 2.5em;
  margin-bottom: 1em;
  font-size: 1.8rem;
}
.prose h3 {
  color: #166534; /* Green-800 */
  font-weight: 700;
  margin-top: 2em;
  margin-bottom: 0.75em;
  font-size: 1.4rem;
}
.prose ul, .prose ol {
  margin-top: 1em;
  margin-bottom: 1em;
}
.prose li {
  margin-top: 0.5em;
  margin-bottom: 0.5em;
}
.prose strong {
  color: #111827;
}
</style>
