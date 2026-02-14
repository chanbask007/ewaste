<template>
  <section id="faq" class="py-20 bg-white">
    <div class="container mx-auto px-4">
      <div class="text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mb-4">Frequently Asked Questions</h2>
        <p class="text-gray-600 max-w-2xl mx-auto">
          Everything you need to know about selling your e-scrap and our recycling process.
        </p>
      </div>

      <div class="max-w-3xl mx-auto space-y-4">
        <div v-for="(faq, index) in faqs" :key="index" class="border border-gray-200 rounded-lg overflow-hidden">
          <button 
            @click="toggle(index)" 
            class="w-full flex justify-between items-center p-5 text-left bg-gray-50 hover:bg-gray-100 transition-colors focus:outline-none"
          >
            <span class="font-semibold text-gray-900">{{ faq.question }}</span>
            <span class="transform transition-transform duration-300" :class="{ 'rotate-180': isOpen === index }">
              <svg class="w-5 h-5 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
            </span>
          </button>
          <div 
            v-show="isOpen === index" 
            class="bg-white p-5 text-gray-600 border-t border-gray-100"
          >
            {{ faq.answer }}
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useHead } from '#imports'

const isOpen = ref(0) // First one open by default

const toggle = (index) => {
  isOpen.value = isOpen.value === index ? -1 : index
}

const faqs = [
  {
    question: "Do you pay for old electronics?",
    answer: "Yes! We pay competitive market rates for most electronic items including laptops, desktops, servers, mobiles, and industrial machinery. The price depends on the condition, age, and quantity of the scrap."
  },
  {
    question: "Is the pickup service really free?",
    answer: "Yes, we offer free doorstep pickup across Maharashtra for qualifying quantities. For single small items from residential addresses, a nominal convenience fee might apply, or you can drop it off at our centers."
  },
  {
    question: "What happens to the data on my hard drive?",
    answer: "Data security is our top priority. We perform certified data wiping (DoD standard) followed by physical destruction (shredding) of all storage media. We provide a Data Destruction Certificate for your records."
  },
  {
    question: "Do you provide a Green Certificate for compliance?",
    answer: "Absolutely. For corporate clients, we issue Form-6 and Green Recycling Certificates that help you meet your Extended Producer Responsibility (EPR) targets and environmental audit requirements."
  },
  {
    question: "What items do you NOT accept?",
    answer: "We generally accept all electronic waste. However, we do not accept radioactive materials, broken tubelights (unless bulk packed), or bio-medical waste."
  },
  {
    question: "How quickly can you arrange a pickup?",
    answer: "Typically, we can arrange a pickup within 24-48 hours of your request, depending on your location and the volume of scrap."
  }
]

// Add Schema.org structured data
const faqSchema = computed(() => ({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": faqs.map(faq => ({
    "@type": "Question",
    "name": faq.question,
    "acceptedAnswer": {
      "@type": "Answer",
      "text": faq.answer
    }
  }))
}))

useHead({
  script: [
    {
      type: 'application/ld+json',
      children: JSON.stringify(faqSchema.value)
    }
  ]
})
</script>
