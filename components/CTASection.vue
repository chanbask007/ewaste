<template>
  <section class="py-20 bg-white">
    <div class="container mx-auto px-4">
      <div class="bg-gradient-to-r from-primary to-primary-dark rounded-3xl p-12 text-center text-white relative overflow-hidden">
        <!-- Background Pattern -->
        <div class="absolute inset-0 opacity-10">
          <svg class="w-full h-full" viewBox="0 0 100 100" preserveAspectRatio="none">
            <defs>
              <pattern id="cta-pattern" patternUnits="userSpaceOnUse" width="15" height="15">
                <circle cx="7.5" cy="7.5" r="6" fill="none" stroke="currentColor" stroke-width="0.5"/>
                <path d="M7.5,1.5 L9,4 L6,4 Z M13.5,7.5 L11,9 L11,6 Z M7.5,13.5 L6,11 L9,11 Z M1.5,7.5 L4,6 L4,9 Z" fill="currentColor"/>
              </pattern>
            </defs>
            <rect width="100%" height="100%" fill="url(#cta-pattern)"/>
          </svg>
        </div>
        
        <div class="relative z-10">
          <h2 class="text-4xl md:text-5xl font-bold mb-6">
            Ready to Transform Your Maintenance Operations?
          </h2>
          <p class="text-xl text-blue-100 mb-10 max-w-3xl mx-auto">
            Join thousands of industrial teams who trust Preventence to minimize downtime, 
            reduce costs, and achieve operational excellence. Start your free trial today.
          </p>
          
          <!-- CTA Buttons -->
          <div class="flex flex-col sm:flex-row gap-4 justify-center mb-12">
            <button class="bg-white text-primary-dark px-8 py-4 rounded-lg font-semibold text-lg hover:bg-blue-50 transition-all duration-300 shadow-lg hover:shadow-xl">
              Start Free Trial
            </button>
            <button class="border-2 border-white text-white px-8 py-4 rounded-lg font-semibold text-lg hover:bg-white hover:text-primary-dark transition-all duration-300">
              Schedule Demo
            </button>
          </div>
          
          <!-- Trust Indicators -->
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            <div>
              <div class="text-2xl font-bold mb-2">14-Day</div>
              <div class="text-blue-200 text-sm">Free Trial</div>
            </div>
            <div>
              <div class="text-2xl font-bold mb-2">No Setup</div>
              <div class="text-blue-200 text-sm">Fees</div>
            </div>
            <div>
              <div class="text-2xl font-bold mb-2">24/7</div>
              <div class="text-blue-200 text-sm">Support</div>
            </div>
            <div>
              <div class="text-2xl font-bold mb-2">30-Day</div>
              <div class="text-blue-200 text-sm">Money Back</div>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Contact Information -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mt-16">
        <div class="text-center p-8 rounded-2xl bg-gray-50 hover:shadow-lg transition-shadow duration-300">
          <div class="w-16 h-16 bg-primary rounded-2xl flex items-center justify-center mx-auto mb-4">
            <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path>
            </svg>
          </div>
          <h3 class="text-xl font-bold text-gray-900 mb-2">Sales Consultation</h3>
          <p class="text-gray-600 mb-4">Speak with our maintenance experts to discuss your specific requirements and get a personalized solution.</p>
          <button class="text-primary font-semibold hover:text-primary-dark transition-colors">
            Call Sales: +1 (555) 123-4567
          </button>
        </div>
        
        <div class="text-center p-8 rounded-2xl bg-gray-50 hover:shadow-lg transition-shadow duration-300">
          <div class="w-16 h-16 bg-primary rounded-2xl flex items-center justify-center mx-auto mb-4">
            <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"></path>
            </svg>
          </div>
          <h3 class="text-xl font-bold text-gray-900 mb-2">Live Chat Support</h3>
          <p class="text-gray-600 mb-4">Get instant answers to your questions from our technical support team available 24/7.</p>
          <button class="text-primary font-semibold hover:text-primary-dark transition-colors">
            Start Chat
          </button>
        </div>
        
        <div class="text-center p-8 rounded-2xl bg-gray-50 hover:shadow-lg transition-shadow duration-300">
          <div class="w-16 h-16 bg-primary rounded-2xl flex items-center justify-center mx-auto mb-4">
            <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"></path>
            </svg>
          </div>
          <h3 class="text-xl font-bold text-gray-900 mb-2">Documentation</h3>
          <p class="text-gray-600 mb-4">Access comprehensive guides, API documentation, and best practices for implementing Preventence.</p>
          <button class="text-primary font-semibold hover:text-primary-dark transition-colors">
            View Documentation
          </button>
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

.from-primary {
  --tw-gradient-from: var(--color-primary);
}

.to-primary-dark {
  --tw-gradient-to: var(--color-primary-dark);
}

.hover\:text-primary-dark:hover {
  color: var(--color-primary-dark);
}
</style>