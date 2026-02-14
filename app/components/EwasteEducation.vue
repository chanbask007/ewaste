<template>
  <section id="education" class="py-20 bg-gray-50 border-t border-gray-100">
    <div class="container mx-auto px-4">
      
      <!-- Intro: The Big Picture -->
      <div class="text-center mb-16">
        <span class="text-green-600 font-semibold tracking-wide uppercase text-sm">Awareness & Education</span>
        <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mt-2 mb-4">Why E-Waste Management Matters</h2>
        <p class="text-gray-600 max-w-3xl mx-auto">
          Electronic waste (e-waste) is the world's fastest-growing domestic waste stream. 
          Understanding its impact is the first step toward a sustainable future.
        </p>
      </div>

      <!-- 1. What is E-Waste? -->
      <div class="flex flex-col md:flex-row items-center gap-12 mb-20">
        <div class="md:w-1/2">
          <div class="relative rounded-2xl overflow-hidden shadow-2xl border border-gray-100 bg-black group aspect-video">
            <!-- YouTube Embed -->
            <iframe 
              class="absolute inset-0 w-full h-full"
              src="https://www.youtube.com/embed/J_s_c220_0Q" 
              title="E-Waste Recycling Documentary" 
              frameborder="0" 
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
              allowfullscreen
            ></iframe>
          </div>
          <p class="mt-4 text-xs text-gray-400 text-center italic">
            Documentary: Recycling e-waste - Good for business and the environment | Source: DW News
          </p>
        </div>
        <div class="md:w-1/2">
          <h3 class="text-2xl font-bold text-gray-900 mb-4">What is E-Waste (WEEE)?</h3>
          <p class="text-gray-600 mb-6 leading-relaxed">
            E-waste, or Waste Electrical and Electronic Equipment (WEEE), describes discarded electrical or electronic devices. This includes used electronics which are destined for refurbishment, reuse, resale, salvage recycling through material recovery, or disposal.
          </p>
          <ul class="space-y-3">
            <li class="flex items-start">
              <span class="text-green-500 mr-2 mt-1">●</span>
              <span class="text-gray-700"><strong>Large Appliances:</strong> Fridges, washing machines, AC units.</span>
            </li>
            <li class="flex items-start">
              <span class="text-green-500 mr-2 mt-1">●</span>
              <span class="text-gray-700"><strong>IT Equipment:</strong> Laptops, PCs, servers, networking gear.</span>
            </li>
            <li class="flex items-start">
              <span class="text-green-500 mr-2 mt-1">●</span>
              <span class="text-gray-700"><strong>Consumer Electronics:</strong> Mobiles, tablets, TVs, cameras.</span>
            </li>
          </ul>
        </div>
      </div>

      <!-- 2. The Hidden Dangers (Hazards) -->
      <div class="bg-red-50 rounded-3xl p-8 md:p-12 mb-20 border border-red-100 relative overflow-hidden">
        <div class="relative z-10">
          <div class="text-center mb-10">
            <h3 class="text-3xl font-bold text-gray-900 mb-4">The Hidden Dangers of Informal Disposal</h3>
            <p class="text-gray-600 max-w-2xl mx-auto">
              When electronics are dumped in landfills or processed by informal scrap dealers (kabadiwalas), they release toxic chemicals into our ecosystem.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-6 rounded-xl shadow-sm border border-red-100 hover:shadow-md transition-shadow">
              <div class="w-12 h-12 bg-red-100 rounded-full flex items-center justify-center mb-4 text-red-600 font-bold text-xl">Pb</div>
              <h4 class="text-lg font-bold text-gray-900 mb-2">Lead Poisoning</h4>
              <p class="text-sm text-gray-600">Found in CRTs and solder. Causes damage to the central nervous system and kidneys, especially in children.</p>
            </div>
            
            <div class="bg-white p-6 rounded-xl shadow-sm border border-red-100 hover:shadow-md transition-shadow">
              <div class="w-12 h-12 bg-red-100 rounded-full flex items-center justify-center mb-4 text-red-600 font-bold text-xl">Hg</div>
              <h4 class="text-lg font-bold text-gray-900 mb-2">Mercury Leakage</h4>
              <p class="text-sm text-gray-600">Found in screens and switches. Contaminates water and fish, leading to severe brain and fetal damage.</p>
            </div>

            <div class="bg-white p-6 rounded-xl shadow-sm border border-red-100 hover:shadow-md transition-shadow">
              <div class="w-12 h-12 bg-red-100 rounded-full flex items-center justify-center mb-4 text-red-600 font-bold text-xl">Cd</div>
              <h4 class="text-lg font-bold text-gray-900 mb-2">Cadmium Exposure</h4>
              <p class="text-sm text-gray-600">Found in rechargeable batteries. Carcinogenic and causes irreversible kidney and bone damage.</p>
            </div>
          </div>
        </div>
      </div>

      <!-- 3. The Benefits (Why Recycle?) -->
      <div class="flex flex-col lg:flex-row-reverse items-center gap-12 mb-20">
        <div class="lg:w-1/2">
           <!-- Placeholder Visual -->
           <div class="bg-green-900 rounded-2xl h-80 flex flex-col items-center justify-center p-8 text-center text-white relative overflow-hidden">
              <div class="absolute inset-0 bg-green-800 opacity-50 transform rotate-12 scale-150"></div>
              <div class="relative z-10">
                <span class="text-6xl font-bold mb-2 block">98%</span>
                <span class="text-xl font-medium block mb-6">Material Recovery Rate</span>
                <p class="text-green-100 text-sm">Through our advanced recycling process, we recover gold, silver, copper, and plastic for reuse.</p>
              </div>
           </div>
        </div>
        <div class="lg:w-1/2">
          <h3 class="text-2xl font-bold text-gray-900 mb-6">Why Choose Authorized Recycling?</h3>
          
          <div class="space-y-6">
            <div class="flex">
              <div class="flex-shrink-0">
                <div class="flex items-center justify-center h-12 w-12 rounded-md bg-green-100 text-green-600">
                  <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                </div>
              </div>
              <div class="ml-4">
                <h4 class="text-lg font-bold text-gray-900">Urban Mining (Economic Value)</h4>
                <p class="mt-1 text-gray-600">
                  Electronics contain precious metals. Recycling 1 million laptops saves the energy equivalent to the electricity used by 3,500 homes in a year.
                </p>
              </div>
            </div>

            <div class="flex">
              <div class="flex-shrink-0">
                <div class="flex items-center justify-center h-12 w-12 rounded-md bg-green-100 text-green-600">
                  <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"></path></svg>
                </div>
              </div>
              <div class="ml-4">
                <h4 class="text-lg font-bold text-gray-900">Data Security</h4>
                <p class="mt-1 text-gray-600">
                  Simply deleting files isn't enough. We use physical destruction (shredding) to ensure your sensitive business or personal data is unrecoverable.
                </p>
              </div>
            </div>

            <div class="flex">
              <div class="flex-shrink-0">
                <div class="flex items-center justify-center h-12 w-12 rounded-md bg-green-100 text-green-600">
                  <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 6l3 1m0 0l-3 9a5.002 5.002 0 006.001 0M6 7l3 9M6 7l6-2m6 2l3-1m-3 1l-3 9a5.002 5.002 0 006.001 0M18 7l3 9m-3-9l-6-2m0-2v2m0 16V5m0 16H9m3 0h3"></path></svg>
                </div>
              </div>
              <div class="ml-4">
                <h4 class="text-lg font-bold text-gray-900">Legal Compliance (EPR)</h4>
                <p class="mt-1 text-gray-600">
                  Under the <strong>E-Waste (Management) Rules, 2016</strong>, bulk consumers and producers in India have legal obligations. We ensure you are 100% audit-ready.
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>
