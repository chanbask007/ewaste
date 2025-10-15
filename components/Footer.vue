<template>
  <footer class="bg-primary-dark text-white py-16">
    <div class="container mx-auto px-4">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 mb-12">
        <!-- Company Info -->
        <div class="lg:col-span-1">
          <div class="flex items-center space-x-2 mb-6">
            <NuxtImg 
              src="/Preventence Transparent logo.png" 
              alt="Preventence Logo" 
              class="h-8 w-auto filter brightness-0 invert"
              loading="lazy"
            />
          </div>
          <p class="text-blue-200 mb-6 leading-relaxed">
            The intelligent preventive maintenance platform that helps industrial teams minimize downtime, 
            reduce costs, and achieve operational excellence through automated workflows and real-time analytics.
          </p>
          <div class="flex space-x-4">
            <a href="#" class="w-10 h-10 bg-white/10 rounded-full flex items-center justify-center hover:bg-white/20 transition-colors">
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                <path d="M24 4.557c-.883.392-1.832.656-2.828.775 1.017-.609 1.798-1.574 2.165-2.724-.951.564-2.005.974-3.127 1.195-.897-.957-2.178-1.555-3.594-1.555-3.179 0-5.515 2.966-4.797 6.045-4.091-.205-7.719-2.165-10.148-5.144-1.29 2.213-.669 5.108 1.523 6.574-.806-.026-1.566-.247-2.229-.616-.054 2.281 1.581 4.415 3.949 4.89-.693.188-1.452.232-2.224.084.626 1.956 2.444 3.379 4.6 3.419-2.07 1.623-4.678 2.348-7.29 2.04 2.179 1.397 4.768 2.212 7.548 2.212 9.142 0 14.307-7.721 13.995-14.646.962-.695 1.797-1.562 2.457-2.549z"/>
              </svg>
            </a>
            <a href="#" class="w-10 h-10 bg-white/10 rounded-full flex items-center justify-center hover:bg-white/20 transition-colors">
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
              </svg>
            </a>
            <a href="#" class="w-10 h-10 bg-white/10 rounded-full flex items-center justify-center hover:bg-white/20 transition-colors">
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12.017 0C5.396 0 .029 5.367.029 11.987c0 5.079 3.158 9.417 7.618 11.174-.105-.949-.199-2.403.041-3.439.219-.937 1.406-5.957 1.406-5.957s-.359-.72-.359-1.781c0-1.663.967-2.911 2.168-2.911 1.024 0 1.518.769 1.518 1.688 0 1.029-.653 2.567-.992 3.992-.285 1.193.6 2.165 1.775 2.165 2.128 0 3.768-2.245 3.768-5.487 0-2.861-2.063-4.869-5.008-4.869-3.41 0-5.409 2.562-5.409 5.199 0 1.033.394 2.143.889 2.741.099.12.112.225.083.345-.09.375-.293 1.199-.333 1.363-.053.225-.172.271-.402.161-1.499-.69-2.436-2.878-2.436-4.626 0-3.767 2.735-7.229 7.881-7.229 4.141 0 7.355 2.95 7.355 6.899 0 4.111-2.595 7.431-6.201 7.431-1.21 0-2.348-.629-2.738-1.378 0 0-.599 2.282-.744 2.840-.282 1.084-1.039 2.441-1.548 3.272 1.189.365 2.434.572 3.741.572C18.598 24.001 23.965 18.634 23.965 12.014 23.965 5.395 18.598.029 12.017.029z"/>
              </svg>
            </a>
          </div>
        </div>
        
        <!-- Products -->
        <div>
          <h3 class="text-xl font-bold mb-6">Platform</h3>
          <ul class="space-y-3 text-blue-200">
            <li><a href="#features" class="hover:text-white transition-colors">Features</a></li>
            <li><a href="#capabilities" class="hover:text-white transition-colors">Capabilities</a></li>
            <li><a href="#" class="hover:text-white transition-colors">Integrations</a></li>
            <li><a href="#" class="hover:text-white transition-colors">API Documentation</a></li>
            <li><a href="#" class="hover:text-white transition-colors">Mobile Apps</a></li>
            <li><a href="#" class="hover:text-white transition-colors">Security</a></li>
          </ul>
        </div>
        
        <!-- Solutions -->
        <div>
          <h3 class="text-xl font-bold mb-6">Solutions</h3>
          <ul class="space-y-3 text-blue-200">
            <li><a href="#" class="hover:text-white transition-colors">Manufacturing</a></li>
            <li><a href="#" class="hover:text-white transition-colors">Warehousing</a></li>
            <li><a href="#" class="hover:text-white transition-colors">Service Providers</a></li>
            <li><a href="#" class="hover:text-white transition-colors">Enterprise</a></li>
            <li><a href="#" class="hover:text-white transition-colors">Small Business</a></li>
          </ul>
        </div>
        
        <!-- Company -->
        <div>
          <h3 class="text-xl font-bold mb-6">Company</h3>
          <ul class="space-y-3 text-blue-200">
            <li><a href="#" class="hover:text-white transition-colors">About Us</a></li>
            <li><a href="#" class="hover:text-white transition-colors">Careers</a></li>
            <li><a href="#" class="hover:text-white transition-colors">News</a></li>
            <li><a href="#" class="hover:text-white transition-colors">Blog</a></li>
            <li><a href="#" class="hover:text-white transition-colors">Contact</a></li>
          </ul>
          
          <h4 class="text-lg font-semibold mb-4 mt-8">Support</h4>
          <ul class="space-y-3 text-blue-200">
            <li><a href="#" class="hover:text-white transition-colors">Help Center</a></li>
            <li><a href="#" class="hover:text-white transition-colors">Documentation</a></li>
            <li><a href="#" class="hover:text-white transition-colors">Status Page</a></li>
          </ul>
        </div>
      </div>
      
      <!-- Newsletter -->
      <div class="border-t border-white/20 pt-12 mb-12">
        <div class="max-w-md mx-auto text-center lg:text-left lg:mx-0">
          <h3 class="text-2xl font-bold mb-4">Stay Updated</h3>
          <p class="text-blue-200 mb-6">Get the latest maintenance insights, product updates, and industry best practices delivered to your inbox.</p>
          <div class="flex flex-col sm:flex-row gap-3">
            <input 
              type="email" 
              placeholder="Enter your email" 
              class="flex-1 px-4 py-3 rounded-lg bg-white/10 border border-white/20 text-white placeholder-blue-200 focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent"
            />
            <button class="bg-primary hover:bg-primary/80 text-white px-6 py-3 rounded-lg font-semibold transition-colors whitespace-nowrap">
              Subscribe
            </button>
          </div>
        </div>
      </div>
      
      <!-- Bottom Bar -->
      <div class="border-t border-white/20 pt-8">
        <div class="flex flex-col md:flex-row justify-between items-center">
          <div class="text-blue-200 mb-4 md:mb-0">
            <p>&copy; 2025 Preventence. All rights reserved.</p>
          </div>
          <div class="flex flex-wrap gap-6 text-blue-200">
            <a href="#" class="hover:text-white transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-white transition-colors">Terms of Service</a>
            <a href="#" class="hover:text-white transition-colors">Cookie Policy</a>
            <a href="#" class="hover:text-white transition-colors">GDPR</a>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.bg-primary {
  background-color: var(--color-primary);
}

.bg-primary-dark {
  background-color: var(--color-primary-dark);
}

.focus\:ring-primary:focus {
  --tw-ring-color: var(--color-primary);
}
</style>