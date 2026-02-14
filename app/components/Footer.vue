<template>
  <footer class="bg-green-900 text-white py-16 border-t border-green-800">
    <div class="container mx-auto px-4">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 mb-12">
        <!-- Company Info -->
        <div class="lg:col-span-1">
          <NuxtLink to="/" class="flex items-center space-x-3 mb-6 group">
            <div class="w-12 h-12 bg-gradient-to-br from-green-500 to-green-700 rounded-xl shadow-md flex items-center justify-center transform group-hover:scale-105 transition-all duration-300 border border-white/10">
              <!-- Custom Circuit Leaf Logo -->
              <svg class="w-7 h-7 text-white" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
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
            <div class="flex flex-col -space-y-1">
              <span class="text-2xl font-extrabold text-white tracking-tight">Maha<span class="text-green-400">Ewaste</span></span>
              <span class="text-[10px] uppercase tracking-widest text-green-300 font-semibold pl-0.5">Certified Recyclers</span>
            </div>
          </NuxtLink>
          <p class="text-green-100 mb-6 leading-relaxed">
            Leading the way in sustainable electronic waste management in Maharashtra. We turn your e-waste into resources, ensuring a cleaner, greener future.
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
          </div>
        </div>
        
        <!-- Services -->
        <div>
          <h3 class="text-xl font-bold mb-6 text-white">Our Services</h3>
          <ul class="space-y-3 text-green-100">
            <li><a href="#" class="hover:text-green-400 transition-colors">E-Waste Recycling</a></li>
            <li><a href="#" class="hover:text-green-400 transition-colors">Data Destruction</a></li>
            <li><a href="#" class="hover:text-green-400 transition-colors">IT Asset Disposition</a></li>
            <li><a href="#" class="hover:text-green-400 transition-colors">Office Pickup</a></li>
            <li><a href="#" class="hover:text-green-400 transition-colors">EPR Consultation</a></li>
          </ul>
        </div>
        
        <!-- Quick Links -->
        <div>
          <h3 class="text-xl font-bold mb-6 text-white">Quick Links</h3>
          <ul class="space-y-3 text-green-100">
            <li><a href="#" class="hover:text-green-400 transition-colors">About Us</a></li>
            <li><a href="#" class="hover:text-green-400 transition-colors">Schedule Pickup</a></li>
            <li><a href="#" class="hover:text-green-400 transition-colors">Pricing</a></li>
            <li><a href="#" class="hover:text-green-400 transition-colors">Blog</a></li>
            <li><a href="#" class="hover:text-green-400 transition-colors">Contact</a></li>
          </ul>
        </div>
        
        <!-- Contact -->
        <div>
          <h3 class="text-xl font-bold mb-6 text-white">Contact Us</h3>
          <ul class="space-y-3 text-green-100">
            <li class="flex items-start">
              <svg class="w-6 h-6 mr-3 text-green-400 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
              </svg>
              <span>Shop no 11, Balaji Palace, Kharadi, Pune, Maharashtra 411014</span>
            </li>
            <li class="flex items-center">
              <svg class="w-6 h-6 mr-3 text-green-400 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path>
              </svg>
              <span>+91 75070 78198</span>
            </li>
            <li class="flex items-center">
              <svg class="w-6 h-6 mr-3 text-green-400 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path>
              </svg>
              <span>Suchkaname94@gmail.com</span>
            </li>
          </ul>
        </div>
      </div>
      
      <!-- Bottom Bar -->
      <div class="border-t border-green-800 pt-8">
        <div class="flex flex-col md:flex-row justify-between items-center">
          <div class="text-green-200 mb-4 md:mb-0">
            <p>&copy; 2026 MahaEwaste. All rights reserved.</p>
          </div>
          <div class="flex flex-wrap gap-6 text-green-200">
            <a href="#" class="hover:text-white transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-white transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>
