<template>
  <section class="bg-gradient-to-br from-green-900 via-green-700 to-green-900 text-white py-24 overflow-hidden relative">
    <!-- Background Pattern -->
    <div class="absolute inset-0 opacity-10">
      <div class="absolute top-0 right-0 w-1/3 h-full">
        <svg viewBox="0 0 200 200" class="w-full h-full">
          <defs>
            <pattern id="circuit" patternUnits="userSpaceOnUse" width="40" height="40">
              <path d="M10 10h20v20h-20z" fill="none" stroke="currentColor" stroke-width="1"/>
              <circle cx="10" cy="10" r="2" fill="currentColor"/>
              <circle cx="30" cy="30" r="2" fill="currentColor"/>
              <path d="M10 10l10 10m0 0l10 10" stroke="currentColor" stroke-width="1"/>
            </pattern>
          </defs>
          <rect width="100%" height="100%" fill="url(#circuit)"/>
        </svg>
      </div>
    </div>
    
    <div class="container mx-auto px-4 relative z-10">
      <div class="flex flex-col lg:flex-row items-center">
        <!-- Text Content -->
        <div class="lg:w-1/2 mb-12 lg:mb-0">
          <div class="mb-6">
            <span class="inline-block bg-green-500/20 text-green-100 px-4 py-2 rounded-full text-sm font-semibold mb-6 border border-green-500/30 backdrop-blur-sm">
              Maharashtra's #1 Certified E-Waste Recycler
            </span>
          </div>
          
          <h1 class="text-5xl md:text-6xl font-extrabold leading-tight mb-6">
            Turn Your <span class="text-transparent bg-clip-text bg-gradient-to-r from-green-300 to-green-100">Electronic Scrap</span> Into Value
          </h1>
          
          <p class="text-xl text-green-100 mb-8 leading-relaxed max-w-xl">
            We buy old computers, laptops, mobiles, and industrial machinery. Get instant quotes, doorstep pickup, and 100% compliant recycling certification.
          </p>
          
          <div class="flex flex-col sm:flex-row gap-4 mb-12">
            <button class="bg-white text-green-800 px-8 py-4 rounded-lg font-bold text-lg hover:bg-green-50 transition-all duration-300 shadow-xl hover:shadow-2xl transform hover:-translate-y-1 flex items-center justify-center">
              <svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path></svg>
              Get Best Price
            </button>
            <button class="border-2 border-white/30 bg-white/10 backdrop-blur-sm text-white px-8 py-4 rounded-lg font-bold text-lg hover:bg-white/20 transition-all duration-300 flex items-center justify-center">
              View Rate Card
            </button>
          </div>
          
          <!-- Trust Badges -->
          <div class="flex items-center gap-6 text-sm text-green-200/80 font-medium">
            <div class="flex items-center gap-2">
              <svg class="w-5 h-5 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
              ISO Certified
            </div>
             <div class="flex items-center gap-2">
              <svg class="w-5 h-5 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
              Govt Authorized
            </div>
             <div class="flex items-center gap-2">
              <svg class="w-5 h-5 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
              Zero Landfill
            </div>
          </div>
        </div>

        <!-- Hero Image / Visual -->
        <div class="lg:w-1/2 relative lg:pl-10">
          <div class="relative bg-white/5 backdrop-blur-md rounded-2xl p-2 border border-white/10 shadow-2xl transform rotate-2 hover:rotate-0 transition-transform duration-500">
             <!-- Placeholder for a high-quality image of E-waste or Happy Customer -->
             <div class="bg-gradient-to-br from-gray-800 to-gray-900 rounded-xl h-80 flex items-center justify-center overflow-hidden relative">
                <div class="absolute inset-0 opacity-20">
                   <!-- Decorative grid or pattern -->
                   <svg class="w-full h-full" viewBox="0 0 100 100"><defs><pattern id="grid" width="10" height="10" patternUnits="userSpaceOnUse"><path d="M 10 0 L 0 0 0 10" fill="none" stroke="white" stroke-width="0.5"/></pattern></defs><rect width="100%" height="100%" fill="url(#grid)" /></svg>
                </div>
                
                <div class="text-center z-10 p-6">
                  <div class="w-20 h-20 bg-green-500 rounded-full flex items-center justify-center mx-auto mb-4 animate-bounce">
                    <svg class="w-10 h-10 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                  </div>
                  <h3 class="text-2xl font-bold text-white mb-2">Instant Payment</h3>
                  <p class="text-gray-300 text-sm">We pay you immediately upon pickup via Bank Transfer or UPI.</p>
                </div>
             </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>