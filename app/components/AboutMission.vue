<template>
  <section id="about" class="py-20 bg-gray-50">
    <div class="container mx-auto px-4">
      <div class="flex flex-col lg:flex-row items-center gap-16">
        <!-- Image/Visual Side -->
        <div class="lg:w-1/2 relative">
          <div class="absolute -top-4 -left-4 w-24 h-24 bg-green-100 rounded-full mix-blend-multiply filter blur-xl opacity-70 animate-blob"></div>
          <div class="absolute -bottom-4 -right-4 w-24 h-24 bg-blue-100 rounded-full mix-blend-multiply filter blur-xl opacity-70 animate-blob animation-delay-2000"></div>
          
          <div class="relative bg-white rounded-2xl shadow-xl overflow-hidden p-8 border border-gray-100">
            <div class="grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="bg-green-50 p-6 rounded-xl">
                  <h4 class="text-3xl font-bold text-green-600 mb-1">50M+</h4>
                  <p class="text-sm text-gray-600">Metric Tons of E-waste generated globally per year</p>
                </div>
                <div class="bg-red-50 p-6 rounded-xl">
                  <h4 class="text-3xl font-bold text-red-500 mb-1">20%</h4>
                  <p class="text-sm text-gray-600">Only 20% is formally recycled</p>
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="bg-blue-50 p-6 rounded-xl">
                  <h4 class="text-3xl font-bold text-blue-600 mb-1">₹5K Cr</h4>
                  <p class="text-sm text-gray-600">Value of recoverable materials lost</p>
                </div>
                <div class="bg-emerald-50 p-6 rounded-xl">
                  <h4 class="text-3xl font-bold text-emerald-600 mb-1">100%</h4>
                  <p class="text-sm text-gray-600">MahaEwaste Compliance Guarantee</p>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Content Side -->
        <div class="lg:w-1/2">
          <div class="inline-flex items-center space-x-2 bg-green-100 px-3 py-1 rounded-full text-green-800 text-sm font-medium mb-6">
            <span class="w-2 h-2 bg-green-500 rounded-full animate-pulse"></span>
            <span>Why It Matters</span>
          </div>
          
          <h2 class="text-4xl font-bold text-gray-900 mb-6 leading-tight">
            Why Professional E-Waste Management is <span class="text-green-600">Critical</span>
          </h2>
          
          <div class="space-y-6 text-gray-600 text-lg">
            <p>
              Electronic waste is the fastest-growing waste stream in the world. When disposed of improperly, it releases toxic substances like lead, mercury, and cadmium into our soil and water.
            </p>
            <p>
              At <span class="font-bold text-gray-900">MahaEwaste</span>, we don't just scrap electronics; we mine them. We recover valuable resources like gold, silver, copper, and rare earth metals, returning them to the circular economy while safely neutralizing hazardous components.
            </p>
          </div>

          <div class="mt-8 space-y-4">
            <div class="flex items-start">
              <div class="flex-shrink-0 w-6 h-6 rounded-full bg-green-100 flex items-center justify-center mt-1">
                <svg class="w-4 h-4 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
              </div>
              <div class="ml-4">
                <h4 class="text-lg font-semibold text-gray-900">Regulatory Compliance</h4>
                <p class="text-gray-500 text-sm">Avoid heavy fines. We provide Green Certificates and Form-6/Form-2 compliance for businesses.</p>
              </div>
            </div>
            
             <div class="flex items-start">
              <div class="flex-shrink-0 w-6 h-6 rounded-full bg-green-100 flex items-center justify-center mt-1">
                <svg class="w-4 h-4 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
              </div>
              <div class="ml-4">
                <h4 class="text-lg font-semibold text-gray-900">Data Security</h4>
                <p class="text-gray-500 text-sm">Your data is your liability. We physically destroy storage media to ensure 0% data leakage.</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
@keyframes blob {
  0% { transform: translate(0px, 0px) scale(1); }
  33% { transform: translate(30px, -50px) scale(1.1); }
  66% { transform: translate(-20px, 20px) scale(0.9); }
  100% { transform: translate(0px, 0px) scale(1); }
}
.animate-blob {
  animation: blob 7s infinite;
}
.animation-delay-2000 {
  animation-delay: 2s;
}
</style>
