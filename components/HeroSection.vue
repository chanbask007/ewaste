<template>
  <section class="bg-gradient-to-br from-primary-dark via-primary to-primary-dark text-white py-20 overflow-hidden relative">
    <!-- Background Pattern -->
    <div class="absolute inset-0 opacity-10">
      <div class="absolute top-0 right-0 w-1/3 h-full">
        <svg viewBox="0 0 200 200" class="w-full h-full">
          <defs>
            <pattern id="gears" patternUnits="userSpaceOnUse" width="40" height="40">
              <circle cx="20" cy="20" r="15" fill="none" stroke="currentColor" stroke-width="2"/>
              <circle cx="20" cy="20" r="8" fill="none" stroke="currentColor" stroke-width="1"/>
              <path d="M20,5 L22,8 L18,8 Z M35,20 L32,22 L32,18 Z M20,35 L18,32 L22,32 Z M5,20 L8,18 L8,22 Z" fill="currentColor"/>
            </pattern>
          </defs>
          <rect width="100%" height="100%" fill="url(#gears)"/>
        </svg>
      </div>
    </div>
    
    <div class="container mx-auto px-4 relative z-10">
      <div class="max-w-4xl">
        <div class="mb-6">
          <span class="inline-block bg-white/20 text-white px-4 py-2 rounded-full text-sm font-medium mb-6">
            Advanced Preventive Maintenance Platform
          </span>
        </div>
        
        <h1 class="text-5xl md:text-6xl font-bold leading-tight mb-6">
          Minimize Downtime,<br>
          <span class="text-transparent bg-clip-text bg-gradient-to-r from-blue-200 to-white">
            Maximize Reliability
          </span>
        </h1>
        
        <p class="text-xl md:text-2xl text-blue-100 mb-8 leading-relaxed max-w-3xl">
          Preventence empowers industrial teams to automate maintenance workflows, 
          track assets in real-time, and extend equipment life through intelligent scheduling and analytics.
        </p>
        
        <div class="flex flex-col sm:flex-row gap-4 mb-12">
          <button class="bg-white text-primary-dark px-8 py-4 rounded-lg font-semibold text-lg hover:bg-blue-50 transition-all duration-300 shadow-lg hover:shadow-xl">
            Start Free Trial
          </button>
          <button class="border-2 border-white text-white px-8 py-4 rounded-lg font-semibold text-lg hover:bg-white hover:text-primary-dark transition-all duration-300">
            Watch Demo
          </button>
        </div>
        
        <!-- Key Stats -->
        <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
          <div>
            <div class="text-3xl font-bold mb-2">99.9%</div>
            <div class="text-blue-200 text-sm">Uptime Achieved</div>
          </div>
          <div>
            <div class="text-3xl font-bold mb-2">50%</div>
            <div class="text-blue-200 text-sm">Downtime Reduction</div>
          </div>
          <div>
            <div class="text-3xl font-bold mb-2">30%</div>
            <div class="text-blue-200 text-sm">Cost Savings</div>
          </div>
          <div>
            <div class="text-3xl font-bold mb-2">24/7</div>
            <div class="text-blue-200 text-sm">Real-time Monitoring</div>
          </div>
        </div>
      </div>
    </div>
    
    <!-- Floating Cards Animation -->
    <div class="hidden lg:block absolute right-10 top-1/2 transform -translate-y-1/2">
      <div class="relative">
        <!-- Dashboard Preview Card -->
        <div class="bg-white/10 backdrop-blur-sm rounded-2xl p-6 w-80 animate-float">
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-white font-semibold">Live Dashboard</h3>
            <div class="w-3 h-3 bg-green-400 rounded-full animate-pulse"></div>
          </div>
          <div class="space-y-3">
            <div class="flex justify-between items-center">
              <span class="text-blue-200">Active Machines</span>
              <span class="text-white font-bold">142/150</span>
            </div>
            <div class="flex justify-between items-center">
              <span class="text-blue-200">Pending Tasks</span>
              <span class="text-white font-bold">23</span>
            </div>
            <div class="flex justify-between items-center">
              <span class="text-blue-200">OEE Score</span>
              <span class="text-green-400 font-bold">94.2%</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.bg-primary {
  background-color: var(--color-primary);
}

.bg-primary-dark {
  background-color: var(--color-primary-dark);
}

.text-primary {
  color: var(--color-primary);
}

.text-primary-dark {
  color: var(--color-primary-dark);
}

.hover\:text-primary-dark:hover {
  color: var(--color-primary-dark);
}

.from-primary-dark {
  --tw-gradient-from: var(--color-primary-dark);
}

.via-primary {
  --tw-gradient-via: var(--color-primary);
}

.to-primary-dark {
  --tw-gradient-to: var(--color-primary-dark);
}

@keyframes float {
  0%, 100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-10px);
  }
}

.animate-float {
  animation: float 3s ease-in-out infinite;
}
</style>