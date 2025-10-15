<template>
  <section id="benefits" class="py-20 bg-gradient-to-br from-primary-dark via-primary to-primary-dark text-white relative overflow-hidden">
    <!-- Background Pattern -->
    <div class="absolute inset-0 opacity-5">
      <svg class="w-full h-full" viewBox="0 0 100 100" preserveAspectRatio="none">
        <defs>
          <pattern id="benefits-pattern" patternUnits="userSpaceOnUse" width="20" height="20">
            <circle cx="10" cy="10" r="8" fill="none" stroke="currentColor" stroke-width="1"/>
            <path d="M10,2 L12,5 L8,5 Z M18,10 L15,12 L15,8 Z M10,18 L8,15 L12,15 Z M2,10 L5,8 L5,12 Z" fill="currentColor"/>
          </pattern>
        </defs>
        <rect width="100%" height="100%" fill="url(#benefits-pattern)"/>
      </svg>
    </div>
    
    <div class="container mx-auto px-4 relative z-10">
      <div class="text-center mb-16">
        <h2 class="text-4xl md:text-5xl font-bold mb-6">
          Transform Your Operations
        </h2>
        <p class="text-xl text-blue-100 max-w-3xl mx-auto">
          Join industry leaders who have revolutionized their maintenance operations with Preventence, 
          achieving measurable improvements in efficiency, reliability, and cost savings.
        </p>
      </div>
      
      <!-- ROI Metrics -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 mb-20">
        <div class="text-center group">
          <div class="bg-white/10 backdrop-blur-sm rounded-2xl p-8 hover:bg-white/20 transition-all duration-300 group-hover:scale-105">
            <div class="text-4xl md:text-5xl font-bold text-white mb-2">50%</div>
            <div class="text-blue-200 text-lg font-medium mb-2">Downtime Reduction</div>
            <div class="text-blue-100 text-sm">Average reduction in unplanned equipment downtime</div>
          </div>
        </div>
        
        <div class="text-center group">
          <div class="bg-white/10 backdrop-blur-sm rounded-2xl p-8 hover:bg-white/20 transition-all duration-300 group-hover:scale-105">
            <div class="text-4xl md:text-5xl font-bold text-white mb-2">30%</div>
            <div class="text-blue-200 text-lg font-medium mb-2">Cost Savings</div>
            <div class="text-blue-100 text-sm">Reduction in overall maintenance costs</div>
          </div>
        </div>
        
        <div class="text-center group">
          <div class="bg-white/10 backdrop-blur-sm rounded-2xl p-8 hover:bg-white/20 transition-all duration-300 group-hover:scale-105">
            <div class="text-4xl md:text-5xl font-bold text-white mb-2">15%</div>
            <div class="text-blue-200 text-lg font-medium mb-2">OEE Improvement</div>
            <div class="text-blue-100 text-sm">Increase in Overall Equipment Effectiveness</div>
          </div>
        </div>
        
        <div class="text-center group">
          <div class="bg-white/10 backdrop-blur-sm rounded-2xl p-8 hover:bg-white/20 transition-all duration-300 group-hover:scale-105">
            <div class="text-4xl md:text-5xl font-bold text-white mb-2">90%</div>
            <div class="text-blue-200 text-lg font-medium mb-2">Task Completion</div>
            <div class="text-blue-100 text-sm">On-time maintenance task completion rate</div>
          </div>
        </div>
      </div>
      
      <!-- Key Benefits Grid -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
        <!-- Left Column -->
        <div class="space-y-8">
          <div class="flex items-start space-x-6 group">
            <div class="flex-shrink-0 w-16 h-16 bg-white/20 rounded-2xl flex items-center justify-center group-hover:bg-white/30 transition-colors duration-300">
              <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
              </svg>
            </div>
            <div>
              <h3 class="text-2xl font-bold text-white mb-3">Minimize Unplanned Downtime</h3>
              <p class="text-blue-100 leading-relaxed">
                Proactive maintenance scheduling and predictive analytics help prevent equipment failures 
                before they occur, ensuring continuous operations and maximum productivity.
              </p>
            </div>
          </div>
          
          <div class="flex items-start space-x-6 group">
            <div class="flex-shrink-0 w-16 h-16 bg-white/20 rounded-2xl flex items-center justify-center group-hover:bg-white/30 transition-colors duration-300">
              <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
              </svg>
            </div>
            <div>
              <h3 class="text-2xl font-bold text-white mb-3">Automate Workflows</h3>
              <p class="text-blue-100 leading-relaxed">
                Intelligent automation reduces manual overhead, ensures consistency, and eliminates 
                human error in maintenance scheduling and task assignment processes.
              </p>
            </div>
          </div>
          
          <div class="flex items-start space-x-6 group">
            <div class="flex-shrink-0 w-16 h-16 bg-white/20 rounded-2xl flex items-center justify-center group-hover:bg-white/30 transition-colors duration-300">
              <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path>
              </svg>
            </div>
            <div>
              <h3 class="text-2xl font-bold text-white mb-3">Extend Asset Life</h3>
              <p class="text-blue-100 leading-relaxed">
                Strategic maintenance planning and comprehensive tracking help maximize equipment 
                lifespan, reducing capital expenditure and improving return on investment.
              </p>
            </div>
          </div>
        </div>
        
        <!-- Right Column -->
        <div class="space-y-8">
          <div class="flex items-start space-x-6 group">
            <div class="flex-shrink-0 w-16 h-16 bg-white/20 rounded-2xl flex items-center justify-center group-hover:bg-white/30 transition-colors duration-300">
              <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 17h5l-5 5v-5zM9 7H4l5-5v5zM21 12l-8-4-8 4 8 4 8-4z"></path>
              </svg>
            </div>
            <div>
              <h3 class="text-2xl font-bold text-white mb-3">Real-Time Tracking</h3>
              <p class="text-blue-100 leading-relaxed">
                Live dashboards and instant notifications provide complete visibility into maintenance 
                activities, enabling quick decision-making and responsive management.
              </p>
            </div>
          </div>
          
          <div class="flex items-start space-x-6 group">
            <div class="flex-shrink-0 w-16 h-16 bg-white/20 rounded-2xl flex items-center justify-center group-hover:bg-white/30 transition-colors duration-300">
              <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
              </svg>
            </div>
            <div>
              <h3 class="text-2xl font-bold text-white mb-3">Data-Rich Analytics</h3>
              <p class="text-blue-100 leading-relaxed">
                Comprehensive reporting and performance metrics provide actionable insights for 
                continuous improvement and strategic maintenance planning decisions.
              </p>
            </div>
          </div>
          
          <div class="flex items-start space-x-6 group">
            <div class="flex-shrink-0 w-16 h-16 bg-white/20 rounded-2xl flex items-center justify-center group-hover:bg-white/30 transition-colors duration-300">
              <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"></path>
              </svg>
            </div>
            <div>
              <h3 class="text-2xl font-bold text-white mb-3">Ensure Compliance</h3>
              <p class="text-blue-100 leading-relaxed">
                Digital SOPs and automated compliance tracking ensure adherence to safety standards 
                and regulatory requirements, reducing risk and maintaining audit readiness.
              </p>
            </div>
          </div>
        </div>
      </div>
      
      <!-- ROI Calculator Section -->
      <div class="bg-white/10 backdrop-blur-sm rounded-3xl p-12 mt-20 text-center">
        <h3 class="text-3xl font-bold text-white mb-6">
          Calculate Your Potential ROI
        </h3>
        <p class="text-blue-100 text-lg mb-8 max-w-2xl mx-auto">
          See how much you could save with Preventence. Our ROI calculator shows potential cost savings 
          based on your operational parameters and industry benchmarks.
        </p>
        <button class="bg-white text-primary-dark px-8 py-4 rounded-lg font-semibold text-lg hover:bg-blue-50 transition-all duration-300 shadow-lg hover:shadow-xl">
          Calculate ROI
        </button>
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

.text-primary-dark {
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
</style>