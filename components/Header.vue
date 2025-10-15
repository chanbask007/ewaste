<template>
  <header class="bg-white shadow-sm sticky top-0 z-50">
    <nav class="container mx-auto px-4 py-4">
      <div class="flex items-center justify-between">
        <!-- Logo -->
        <div class="flex items-center space-x-2">
          <div class="w-10 h-10 bg-blue-600 rounded-lg flex items-center justify-center">
            <span class="text-white font-bold text-lg">P</span>
          </div>
          <span class="text-xl font-bold text-gray-900">Preventence</span>
        </div>
        
        <!-- Desktop Navigation -->
        <div class="hidden md:flex items-center space-x-8">
          <a href="#features" class="text-gray-600 hover:text-blue-600 transition-colors">Features</a>
          <a href="#capabilities" class="text-gray-600 hover:text-blue-600 transition-colors">Capabilities</a>
          <a href="#customers" class="text-gray-600 hover:text-blue-600 transition-colors">Industries</a>
          <a href="#benefits" class="text-gray-600 hover:text-blue-600 transition-colors">Benefits</a>
        </div>
        
        <!-- CTA Buttons -->
        <div class="flex items-center space-x-4">
          <button class="text-blue-600 hover:text-blue-800 transition-colors font-medium">
            Sign In
          </button>
          <button class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-2 rounded-lg font-medium transition-colors">
            Get Started
          </button>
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
          <a href="#features" class="text-gray-600 hover:text-blue-600 transition-colors" @click="closeMobileMenu">Features</a>
          <a href="#capabilities" class="text-gray-600 hover:text-blue-600 transition-colors" @click="closeMobileMenu">Capabilities</a>
          <a href="#customers" class="text-gray-600 hover:text-blue-600 transition-colors" @click="closeMobileMenu">Industries</a>
          <a href="#benefits" class="text-gray-600 hover:text-blue-600 transition-colors" @click="closeMobileMenu">Benefits</a>
          <div class="flex flex-col space-y-2 pt-2">
            <button class="text-blue-600 hover:text-blue-800 transition-colors font-medium text-left">
              Sign In
            </button>
            <button class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-2 rounded-lg font-medium transition-colors">
              Get Started
            </button>
          </div>
        </div>
      </div>
    </nav>
  </header>
</template>

<script setup>
import { ref } from 'vue'

const mobileMenuOpen = ref(false)

const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}
</script>