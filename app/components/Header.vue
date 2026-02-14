<template>
  <header class="bg-white shadow-sm sticky top-0 z-50">
    <nav class="container mx-auto px-4 py-3">
      <div class="flex items-center justify-between">
        <!-- Logo -->
        <NuxtLink to="/" class="flex items-center h-14 cursor-pointer group" @click="scrollToTop">
          <div class="flex items-center space-x-3">
            <div class="w-10 h-10 bg-gradient-to-br from-green-500 to-green-700 rounded-xl shadow-md flex items-center justify-center transform group-hover:scale-105 transition-all duration-300">
              <!-- Custom Circuit Leaf Logo -->
              <svg class="w-6 h-6 text-white" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                <!-- Leaf Outline -->
                <path d="M20.2 13.2C21.6 10.5 21.6 6.8 19.4 4.6C17.2 2.4 13.5 2.4 10.8 3.8C8.5 5 2 12 2 12C2 12 9 18.5 10.2 20.8C11.5 23.5 15.2 23.5 17.4 21.3C19.6 19.1 19.6 15.4 18.2 12.8" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                <!-- Center Vein / Circuit Path -->
                <path d="M15 9L9 15" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                <!-- Circuit Nodes -->
                <circle cx="15" cy="9" r="1.5" fill="currentColor"/>
                <circle cx="9" cy="15" r="1.5" fill="currentColor"/>
                <!-- Tech Accent -->
                <path d="M17 5L19 3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-opacity="0.5"/>
              </svg>
            </div>
            <div class="flex flex-col -space-y-0.5">
              <span class="text-xl font-extrabold text-gray-900 tracking-tight">Maha<span class="text-green-600">Ewaste</span></span>
              <span class="text-[9px] uppercase tracking-widest text-gray-500 font-semibold pl-0.5">Certified Recyclers</span>
            </div>
          </div>
        </NuxtLink>
        
        <!-- Desktop Navigation -->
        <div class="hidden md:flex items-center space-x-8">
          <NuxtLink to="/#features" class="text-gray-600 hover:text-green-600 transition-colors">Services</NuxtLink>
          <NuxtLink to="/what-we-buy" class="text-gray-600 hover:text-green-600 transition-colors">What We Buy</NuxtLink>
          <NuxtLink to="/#process" class="text-gray-600 hover:text-green-600 transition-colors">Process</NuxtLink>
          <NuxtLink to="/compliance" class="text-gray-600 hover:text-green-600 transition-colors">Compliance</NuxtLink>
          <NuxtLink to="/blog" class="text-gray-600 hover:text-green-600 transition-colors">Blog</NuxtLink>
          <NuxtLink to="/resources" class="text-gray-600 hover:text-green-600 transition-colors">Resources</NuxtLink>
          <NuxtLink to="/#contact" class="text-gray-600 hover:text-green-600 transition-colors">Contact</NuxtLink>
        </div>
        
        <!-- CTA Buttons -->
        <div class="hidden md:flex items-center space-x-4">
          <NuxtLink to="/#contact" class="bg-green-600 hover:bg-green-700 text-white px-6 py-2 rounded-lg font-medium transition-colors shadow-md hover:shadow-lg">
            Schedule Pickup
          </NuxtLink>
        </div>
        
        <!-- Mobile Menu Button -->
        <button class="md:hidden text-gray-600" @click="toggleMobileMenu">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
          </svg>
        </button>
      </div>
      
      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" class="md:hidden mt-4 pb-4 border-t border-gray-200 pt-4">
        <div class="flex flex-col space-y-3">
          <NuxtLink to="/#features" class="text-gray-600 hover:text-green-600 transition-colors" @click="closeMobileMenu">Services</NuxtLink>
          <NuxtLink to="/what-we-buy" class="text-gray-600 hover:text-green-600 transition-colors" @click="closeMobileMenu">What We Buy</NuxtLink>
          <NuxtLink to="/#process" class="text-gray-600 hover:text-green-600 transition-colors" @click="closeMobileMenu">Process</NuxtLink>
          <NuxtLink to="/compliance" class="text-gray-600 hover:text-green-600 transition-colors" @click="closeMobileMenu">Compliance</NuxtLink>
          <NuxtLink to="/blog" class="text-gray-600 hover:text-green-600 transition-colors" @click="closeMobileMenu">Blog</NuxtLink>
          <NuxtLink to="/resources" class="text-gray-600 hover:text-green-600 transition-colors" @click="closeMobileMenu">Resources</NuxtLink>
          <NuxtLink to="/#contact" class="text-gray-600 hover:text-green-600 transition-colors" @click="closeMobileMenu">Contact</NuxtLink>
          <div class="flex flex-col space-y-2 pt-2">
            <NuxtLink to="/#contact" class="bg-green-600 hover:bg-green-700 text-white px-6 py-2 rounded-lg font-medium transition-colors text-center" @click="closeMobileMenu">
              Schedule Pickup
            </NuxtLink>
          </div>
        </div>
      </div>
    </nav>
  </header>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const mobileMenuOpen = ref(false)

const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
</script>
