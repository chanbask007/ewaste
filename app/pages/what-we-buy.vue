<template>
  <div class="pt-10 pb-20 container mx-auto px-4">
    <!-- Header Section -->
    <div class="text-center mb-16">
      <span class="text-green-600 font-semibold tracking-wide uppercase text-sm">Comprehensive List</span>
      <h1 class="text-4xl md:text-5xl font-bold text-gray-900 mt-2 mb-6">What We Buy</h1>
      <p class="text-gray-600 max-w-3xl mx-auto text-lg">
        We offer competitive rates for a wide range of electronic scrap. From corporate IT assets to industrial machinery, if it's electronic, we buy it.
      </p>
    </div>

    <!-- Categories Grid -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 mb-20">
      
      <!-- Computing -->
      <div class="bg-white rounded-2xl p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow group">
        <div class="w-12 h-12 bg-green-100 rounded-lg flex items-center justify-center mb-6 text-green-600 group-hover:scale-110 transition-transform">
           <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path></svg>
        </div>
        <h3 class="text-xl font-bold text-gray-900 mb-4">Computing & IT Assets</h3>
        <ul class="space-y-3 text-gray-600 text-sm">
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-green-500 rounded-full mr-2"></span>Laptops, Notebooks & Docking Stations</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-green-500 rounded-full mr-2"></span>Desktop PCs & Computers</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-green-500 rounded-full mr-2"></span>Servers & Server Racks</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-green-500 rounded-full mr-2"></span>Tablets, iPads & Kindles</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-green-500 rounded-full mr-2"></span>CPUs, Memory (RAM) & Hard Drives</li>
        </ul>
      </div>

      <!-- Networking -->
      <div class="bg-white rounded-2xl p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow group">
         <div class="w-12 h-12 bg-blue-100 rounded-lg flex items-center justify-center mb-6 text-blue-600 group-hover:scale-110 transition-transform">
           <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8.111 16.404a5.5 5.5 0 017.778 0M12 20h.01m-7.08-7.071c3.904-3.905 10.236-3.905 14.141 0M1.394 9.393c5.857-5.857 15.355-5.857 21.213 0"></path></svg>
        </div>
        <h3 class="text-xl font-bold text-gray-900 mb-4">Networking & Telecom</h3>
        <ul class="space-y-3 text-gray-600 text-sm">
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-blue-500 rounded-full mr-2"></span>Routers, Modems & Switches</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-blue-500 rounded-full mr-2"></span>Networking Equipment</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-blue-500 rounded-full mr-2"></span>Telecom & Conferencing Gear</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-blue-500 rounded-full mr-2"></span>Office Telephones & Walkie Talkies</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-blue-500 rounded-full mr-2"></span>Security Cameras & Equipment</li>
        </ul>
      </div>

      <!-- Power & Batteries -->
      <div class="bg-white rounded-2xl p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow group">
         <div class="w-12 h-12 bg-orange-100 rounded-lg flex items-center justify-center mb-6 text-orange-600 group-hover:scale-110 transition-transform">
           <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
        </div>
        <h3 class="text-xl font-bold text-gray-900 mb-4">Power & Batteries</h3>
        <ul class="space-y-3 text-gray-600 text-sm">
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-orange-500 rounded-full mr-2"></span>UPS, APC & Backup Devices</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-orange-500 rounded-full mr-2"></span>Auto & Forklift Batteries (Lead-Acid)</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-orange-500 rounded-full mr-2"></span>Laptop & Cell Phone Batteries</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-orange-500 rounded-full mr-2"></span>Power Supplies & Transformers</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-orange-500 rounded-full mr-2"></span>Electronic Motors & Meters</li>
        </ul>
      </div>

      <!-- Mobile & Consumer -->
      <div class="bg-white rounded-2xl p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow group">
         <div class="w-12 h-12 bg-purple-100 rounded-lg flex items-center justify-center mb-6 text-purple-600 group-hover:scale-110 transition-transform">
           <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 18h.01M8 21h8a2 2 0 002-2V5a2 2 0 00-2-2H8a2 2 0 00-2 2v14a2 2 0 002 2z"></path></svg>
        </div>
        <h3 class="text-xl font-bold text-gray-900 mb-4">Consumer Electronics</h3>
        <ul class="space-y-3 text-gray-600 text-sm">
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-purple-500 rounded-full mr-2"></span>Cell Phones & Smartphones</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-purple-500 rounded-full mr-2"></span>Game Consoles (Xbox, PlayStation)</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-purple-500 rounded-full mr-2"></span>TVs (All Types: LED, LCD, Plasma)</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-purple-500 rounded-full mr-2"></span>DVRs & Digital Cable Boxes</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-purple-500 rounded-full mr-2"></span>Projectors & Cameras</li>
        </ul>
      </div>

      <!-- Components & Cables -->
      <div class="bg-white rounded-2xl p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow group">
         <div class="w-12 h-12 bg-yellow-100 rounded-lg flex items-center justify-center mb-6 text-yellow-600 group-hover:scale-110 transition-transform">
           <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"></path></svg>
        </div>
        <h3 class="text-xl font-bold text-gray-900 mb-4">Components & Accessories</h3>
        <ul class="space-y-3 text-gray-600 text-sm">
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-yellow-500 rounded-full mr-2"></span>Printed Circuit Boards (PCB)</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-yellow-500 rounded-full mr-2"></span>IC Chips & Misc Components</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-yellow-500 rounded-full mr-2"></span>Wires, Cables & Power Cords</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-yellow-500 rounded-full mr-2"></span>Adapters & Chargers</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-yellow-500 rounded-full mr-2"></span>Toner Cartridges</li>
        </ul>
      </div>

      <!-- Industrial & Misc -->
      <div class="bg-white rounded-2xl p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow group">
         <div class="w-12 h-12 bg-red-100 rounded-lg flex items-center justify-center mb-6 text-red-600 group-hover:scale-110 transition-transform">
           <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z"></path></svg>
        </div>
        <h3 class="text-xl font-bold text-gray-900 mb-4">Industrial & Misc</h3>
        <ul class="space-y-3 text-gray-600 text-sm">
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-red-500 rounded-full mr-2"></span>Industrial Testing Equipment</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-red-500 rounded-full mr-2"></span>Credit Card Machines (POS)</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-red-500 rounded-full mr-2"></span>Monitors & Screens (All Types)</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-red-500 rounded-full mr-2"></span>Electronic Meters</li>
          <li class="flex items-center"><span class="w-1.5 h-1.5 bg-red-500 rounded-full mr-2"></span>Lab Equipment</li>
        </ul>
      </div>
    </div>

    <!-- CTA -->
    <div class="bg-green-900 rounded-3xl p-8 md:p-12 text-center text-white relative overflow-hidden shadow-2xl">
       <!-- Decoration -->
       <div class="absolute top-0 right-0 w-64 h-64 bg-green-500 rounded-full mix-blend-overlay filter blur-3xl opacity-20"></div>
       <div class="absolute bottom-0 left-0 w-64 h-64 bg-blue-500 rounded-full mix-blend-overlay filter blur-3xl opacity-20"></div>

       <div class="relative z-10">
          <h2 class="text-3xl font-bold mb-4">Have something not listed here?</h2>
          <p class="text-green-100 mb-8 max-w-2xl mx-auto">
            We likely buy it too. If it runs on electricity or battery, we can recycle it. Contact our valuation team for a custom quote.
          </p>
          <div class="flex flex-col sm:flex-row justify-center gap-4">
             <NuxtLink to="/#contact" class="bg-white text-green-900 px-8 py-3 rounded-lg font-bold hover:bg-green-50 transition-colors shadow-lg">
               Get Custom Quote
             </NuxtLink>
             <a href="https://wa.me/917507078198" target="_blank" class="border-2 border-white text-white px-8 py-3 rounded-lg font-bold hover:bg-white/10 transition-colors flex items-center justify-center">
               <svg class="w-5 h-5 mr-2" fill="currentColor" viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.008-.57-.008-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/></svg>
               Send Photo for Quote
             </a>
          </div>
       </div>
    </div>
  </div>
</template>

<script setup>
import { useHead } from '#imports'

useHead({
  title: 'What We Buy - Complete E-Waste Rate Card | MahaEwaste',
  meta: [
    { name: 'description', content: 'We buy laptops, servers, batteries, cables, and industrial machinery. Check our comprehensive list of accepted electronic scrap items.' }
  ]
})
</script>
