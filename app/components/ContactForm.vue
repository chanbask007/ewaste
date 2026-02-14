<template>
  <section id="contact" class="py-20 bg-white">
    <div class="container mx-auto px-4">
      <div class="flex flex-col lg:flex-row gap-12 bg-gray-50 rounded-3xl overflow-hidden shadow-2xl">
        
        <!-- Contact Form Side -->
        <div class="lg:w-3/5 p-8 md:p-12">
          <div class="mb-8">
            <h2 class="text-3xl font-bold text-gray-900 mb-2">Schedule a Pickup</h2>
            <p class="text-gray-600">Get a free quote for your electronic waste today.</p>
          </div>

          <form class="space-y-6" @submit.prevent="sendToWhatsApp">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Name / Company Name</label>
                <input 
                  type="text" 
                  v-model="formData.name"
                  class="w-full px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-green-500 focus:border-green-500 transition-colors" 
                  placeholder="Enter name"
                  required
                >
              </div>
              <div>
                <label class="block text-sm font-medium text-gray-700 mb-2">Phone Number</label>
                <input 
                  type="tel" 
                  v-model="formData.phone"
                  class="w-full px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-green-500 focus:border-green-500 transition-colors" 
                  placeholder="10-digit mobile number"
                  required
                >
              </div>
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">Email Address</label>
              <input 
                type="email" 
                v-model="formData.email"
                class="w-full px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-green-500 focus:border-green-500 transition-colors" 
                placeholder="you@company.com"
              >
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">Scrap Type</label>
              <select 
                v-model="formData.scrapType"
                class="w-full px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-green-500 focus:border-green-500 transition-colors bg-white"
              >
                <option>Mixed E-Waste</option>
                <option>IT Assets (Laptops/Computers)</option>
                <option>Batteries</option>
                <option>Industrial Machinery</option>
                <option>Other</option>
              </select>
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">Approx Quantity / Message</label>
              <textarea 
                rows="4" 
                v-model="formData.message"
                class="w-full px-4 py-3 rounded-lg border border-gray-300 focus:ring-2 focus:ring-green-500 focus:border-green-500 transition-colors" 
                placeholder="Tell us what you have..."
              ></textarea>
            </div>

            <button 
              type="submit" 
              class="w-full bg-green-600 hover:bg-green-700 text-white font-bold py-4 rounded-lg shadow-lg hover:shadow-xl transition-all duration-300 flex items-center justify-center"
            >
              <svg class="w-6 h-6 mr-2" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.008-.57-.008-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/>
              </svg>
              Request Free Pickup via WhatsApp
            </button>
          </form>
        </div>

        <!-- Info Side -->
        <div class="lg:w-2/5 bg-green-900 text-white p-8 md:p-12 flex flex-col justify-between">
          <div>
            <h3 class="text-2xl font-bold mb-6">Contact Information</h3>
            <p class="text-green-100 mb-8">
              We cover all major industrial areas in Maharashtra including Mumbai, Pune, Nashik, and Aurangabad.
            </p>

            <div class="space-y-6">
              <div class="flex items-start space-x-4">
                <div class="bg-white/10 p-3 rounded-lg">
                  <svg class="w-6 h-6 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path></svg>
                </div>
                <div>
                  <h4 class="font-bold text-lg">Head Office</h4>
                  <p class="text-green-200 text-sm">Shop no 11, Balaji Palace, behind axis bank,<br>Pandhari Nagar, Kharadi, Pune, Maharashtra 411014</p>
                </div>
              </div>

              <div class="flex items-start space-x-4">
                <div class="bg-white/10 p-3 rounded-lg">
                  <svg class="w-6 h-6 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path></svg>
                </div>
                <div>
                  <h4 class="font-bold text-lg">Call Us</h4>
                  <p class="text-green-200 text-sm">Mon-Sat from 9am to 7pm</p>
                  <p class="text-white font-bold text-lg">+91 75070 78198</p>
                </div>
              </div>

              <div class="flex items-start space-x-4">
                <div class="bg-white/10 p-3 rounded-lg">
                  <svg class="w-6 h-6 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path></svg>
                </div>
                <div>
                  <h4 class="font-bold text-lg">Email</h4>
                  <p class="text-white text-lg">Suchkaname94@gmail.com</p>
                </div>
              </div>
            </div>
          </div>

          <!-- Map Placeholder -->
          <div class="mt-8 rounded-xl h-48 overflow-hidden shadow-lg border-2 border-green-700/30">
            <iframe 
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3782.36141443697!2d73.93584381165158!3d18.55208628247076!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3bc2ebcd05e76469%3A0xbe0f84072bb5033b!2sMahaEwaste%20Recycling!5e0!3m2!1sen!2sin!4v1700000000000!5m2!1sen!2sin" 
              width="100%" 
              height="100%" 
              style="border:0;" 
              allowfullscreen="" 
              loading="lazy" 
              referrerpolicy="no-referrer-when-downgrade">
            </iframe>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { reactive } from 'vue'

const formData = reactive({
  name: '',
  phone: '',
  email: '',
  scrapType: 'Mixed E-Waste',
  message: ''
})

const sendToWhatsApp = () => {
  const phoneNumber = '917507078198' // Replace with your actual WhatsApp business number
  
  const text = `
*New Pickup Request*
------------------
*Name:* ${formData.name}
*Phone:* ${formData.phone}
*Email:* ${formData.email}
*Type:* ${formData.scrapType}
*Message:* ${formData.message}
------------------
  `.trim()

  const encodedText = encodeURIComponent(text)
  const whatsappUrl = `https://wa.me/${phoneNumber}?text=${encodedText}`
  
  window.open(whatsappUrl, '_blank')
}
</script>