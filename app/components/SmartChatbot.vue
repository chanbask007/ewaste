<template>
  <div class="fixed bottom-6 right-6 z-50 flex flex-col items-end font-sans">
    
    <!-- Chat Window -->
    <transition name="slide-fade">
      <div v-if="isOpen" class="bg-white w-[350px] md:w-[380px] h-[550px] rounded-2xl shadow-2xl flex flex-col overflow-hidden border border-gray-200 mb-4 ring-1 ring-black/5">
        
        <!-- Header -->
        <div class="bg-gradient-to-r from-green-700 to-green-600 p-4 flex items-center justify-between text-white shadow-md">
          <div class="flex items-center space-x-3">
            <div class="relative">
              <div class="w-10 h-10 bg-white/20 backdrop-blur-sm rounded-full flex items-center justify-center border border-white/30">
                <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path></svg>
              </div>
              <div class="absolute bottom-0 right-0 w-3 h-3 bg-green-400 rounded-full border-2 border-green-700 animate-pulse"></div>
            </div>
            <div>
              <h3 class="font-bold text-sm tracking-wide">MahaBot Assistant</h3>
              <p class="text-[10px] text-green-100 opacity-90">Usually replies in 2s</p>
            </div>
          </div>
          <div class="flex items-center space-x-2">
            <!-- Reset Button -->
            <button @click="resetChat" title="Restart Chat" class="text-white/70 hover:text-white hover:bg-white/10 rounded-full p-1.5 transition-colors">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"></path></svg>
            </button>
            <!-- Close Button -->
            <button @click="toggleChat" class="text-white/70 hover:text-white hover:bg-white/10 rounded-full p-1.5 transition-colors">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
            </button>
          </div>
        </div>

        <!-- Messages Area -->
        <div ref="messagesContainer" class="flex-1 overflow-y-auto p-4 space-y-4 bg-slate-50 scroll-smooth">
          <div v-for="(msg, index) in messages" :key="index" class="flex flex-col" :class="msg.sender === 'user' ? 'items-end' : 'items-start'">
            
            <!-- Bot Avatar for Bot Messages -->
            <div v-if="msg.sender === 'bot'" class="flex items-end max-w-[90%]">
               <div class="w-6 h-6 bg-green-100 rounded-full flex-shrink-0 mr-2 flex items-center justify-center mb-1">
                 <span class="text-[10px] font-bold text-green-700">MB</span>
               </div>
               <div class="bg-white text-gray-800 border border-gray-200 px-4 py-2.5 rounded-2xl rounded-bl-none shadow-sm text-sm leading-relaxed">
                  <p v-html="msg.text"></p>
               </div>
            </div>

            <!-- User Message Bubble -->
            <div v-else class="bg-green-600 text-white px-4 py-2.5 rounded-2xl rounded-br-none shadow-md text-sm leading-relaxed max-w-[85%]">
              <p>{{ msg.text }}</p>
            </div>

            <!-- TimeStamp -->
            <span class="text-[10px] text-gray-400 mt-1 px-1" :class="msg.sender === 'user' ? 'text-right' : 'text-left ml-8'">
              {{ msg.time }}
            </span>

          </div>
          
          <!-- Typing Indicator -->
          <div v-if="isTyping" class="flex items-end">
             <div class="w-6 h-6 bg-green-100 rounded-full flex-shrink-0 mr-2 flex items-center justify-center mb-1">
                 <span class="text-[10px] font-bold text-green-700">MB</span>
             </div>
             <div class="bg-white border border-gray-200 px-4 py-3 rounded-2xl rounded-bl-none w-fit shadow-sm">
                <div class="flex space-x-1">
                  <div class="w-1.5 h-1.5 bg-gray-400 rounded-full animate-bounce"></div>
                  <div class="w-1.5 h-1.5 bg-gray-400 rounded-full animate-bounce" style="animation-delay: 0.2s"></div>
                  <div class="w-1.5 h-1.5 bg-gray-400 rounded-full animate-bounce" style="animation-delay: 0.4s"></div>
                </div>
             </div>
          </div>
        </div>

        <!-- Input / Interaction Area -->
        <div class="p-4 bg-white border-t border-gray-100 min-h-[80px] flex flex-col justify-end">
          
          <!-- Error Message Toast -->
          <div v-if="errorMessage" class="mb-2 text-center">
            <span class="text-xs text-red-600 bg-red-50 px-2 py-1 rounded-md border border-red-100 animate-pulse">
              ⚠️ {{ errorMessage }}
            </span>
          </div>

          <!-- Options (Chips) -->
          <div v-if="currentStepData.type === 'options' && !isTyping" class="flex flex-wrap gap-2 justify-end">
            <button 
              v-for="opt in currentStepData.options" 
              :key="opt.label"
              @click="handleOption(opt)"
              class="text-xs font-semibold px-4 py-2 bg-white text-green-700 border border-green-200 rounded-full hover:bg-green-600 hover:text-white hover:border-green-600 hover:shadow-md transition-all duration-300 transform active:scale-95"
            >
              {{ opt.label }}
            </button>
          </div>

          <!-- Text Input -->
          <form v-if="currentStepData.type === 'input' && !isTyping" @submit.prevent="handleInput" class="flex gap-2 items-center w-full">
            <button 
              type="button" 
              @click="goBack" 
              class="text-gray-400 hover:text-gray-600 p-2 rounded-full hover:bg-gray-100 transition-colors"
              title="Go Back"
              v-if="history.length > 1"
            >
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path></svg>
            </button>
            
            <input 
              ref="textInput"
              v-model="userInput" 
              type="text" 
              :placeholder="currentStepData.placeholder || 'Type your message...'"
              class="flex-1 px-4 py-2.5 text-sm border border-gray-300 rounded-full focus:outline-none focus:border-green-500 focus:ring-2 focus:ring-green-100 transition-all"
            >
            <button 
              type="submit"
              class="bg-green-600 text-white p-2.5 rounded-full hover:bg-green-700 transition-all shadow-md disabled:opacity-50 disabled:cursor-not-allowed transform active:scale-90"
              :disabled="!userInput.trim()"
            >
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8"></path></svg>
            </button>
          </form>

          <!-- End State -->
          <div v-if="currentStepData.type === 'end' && !isTyping" class="text-center w-full">
            <a 
              :href="whatsappLink" 
              target="_blank"
              class="group flex items-center justify-center w-full bg-[#25D366] text-white font-bold py-3 rounded-xl hover:bg-[#20bd5a] transition-all shadow-lg hover:shadow-green-200 transform hover:-translate-y-0.5"
            >
              <svg class="w-5 h-5 mr-2 group-hover:animate-bounce" fill="currentColor" viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.008-.57-.008-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"></path></svg>
              Open WhatsApp
            </a>
            <p class="text-[10px] text-gray-400 mt-2">Redirects to +91 75070 78198</p>
          </div>

        </div>
      </div>
    </transition>

    <!-- Trigger Button -->
    <button 
      @click="toggleChat"
      class="group flex items-center justify-center w-16 h-16 bg-green-600 rounded-full shadow-2xl hover:bg-green-700 transition-all duration-300 hover:scale-105 active:scale-95 relative border-4 border-white/20"
    >
      <span v-if="!isOpen" class="absolute right-full mr-4 bg-gray-900 text-white text-xs font-bold px-3 py-1.5 rounded-lg shadow-xl opacity-0 group-hover:opacity-100 transition-opacity whitespace-nowrap arrow-right">
        Chat with Expert
      </span>
      
      <svg v-if="!isOpen" class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 10h.01M12 10h.01M16 10h.01M9 16H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-5l-5 5v-5z"></path></svg>
      <svg v-else class="w-7 h-7 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
      
      <!-- Notification Dot -->
      <span v-if="!isOpen" class="absolute top-1 right-1 w-3.5 h-3.5 bg-red-500 rounded-full border-2 border-green-600 animate-bounce"></span>
    </button>

  </div>
</template>

<script setup>
import { ref, computed, nextTick, onMounted, watch } from 'vue'

const isOpen = ref(false)
const isTyping = ref(false)
const userInput = ref('')
const messagesContainer = ref(null)
const textInput = ref(null)
const errorMessage = ref('')

// State Management
const messages = ref([])
const currentStep = ref('start')
const history = ref([]) // Stack for Back functionality
const collectedData = ref({})

// Time-based Greeting
const getGreeting = () => {
  const hour = new Date().getHours()
  if (hour < 12) return "Good Morning! ☀️"
  if (hour < 18) return "Good Afternoon! 🌤️"
  return "Good Evening! 🌙"
}

// Logic Flow Definition
// Each step can be a function that returns the config (for dynamic text)
const chatFlow = {
  start: {
    message: () => `${getGreeting()} I'm MahaBot. Before we begin, may I know your name?`,
    type: 'input',
    field: 'userName',
    placeholder: 'Enter your name...',
    validation: (val) => val.length > 2 || "Name is too short.",
    next: 'identify_type'
  },
  identify_type: {
    message: (data) => `Thanks ${data.userName}! 👋 How can I help you today?`,
    type: 'options',
    options: [
      { label: '🏢 Corporate / B2B', next: 'corp_type' },
      { label: '🏠 Household Pickup', next: 'indiv_item' },
      { label: '💰 Check Rates', next: 'rate_inquiry' },
      { label: '🤝 Become Partner', next: 'dealer_end' }
    ]
  },
  
  // --- Rate Inquiry Flow ---
  rate_inquiry: {
    message: () => "Our rates depend on volume and condition (e.g. Working Laptops vs Scrap). What material do you have?",
    type: 'options',
    options: [
      { label: 'Bulk IT Assets', next: 'corp_type' },
      { label: 'Industrial Scrap', next: 'corp_qty' },
      { label: 'Home Appliances', next: 'indiv_item' }
    ]
  },

  // --- Corporate Flow ---
  corp_type: {
    message: () => "Got it. We offer valuation for assets. What category?",
    type: 'options',
    field: 'assetType',
    options: [
      { label: '💻 Laptops/Desktops', next: 'corp_qty' },
      { label: '🖧 Servers/Network', next: 'corp_qty' },
      { label: '🔋 Batteries/UPS', next: 'corp_qty' },
      { label: '🏭 Plant Machinery', next: 'corp_qty' }
    ]
  },
  corp_qty: {
    message: () => "Approximate quantity? (e.g. 50 units, 500 kgs)",
    type: 'input',
    field: 'quantity',
    placeholder: 'e.g. 100 laptops',
    validation: (val) => val.length > 0 || "Please enter a quantity.",
    next: 'corp_contact'
  },
  corp_contact: {
    message: () => "We will need to send a quote. What is your mobile number?",
    type: 'input',
    field: 'phone',
    placeholder: '10-digit mobile number',
    validation: (val) => /^[6-9]\d{9}$/.test(val) || "Please enter a valid 10-digit Indian mobile number.",
    next: 'corp_end'
  },
  corp_end: {
    message: (data) => `Perfect. I've prepared a priority request for ${data.userName}. Click below to send.`,
    type: 'end'
  },

  // --- Individual Flow ---
  indiv_item: {
    message: () => "We do doorstep pickup for bulk items. What do you wish to recycle?",
    type: 'options',
    field: 'itemType',
    options: [
      { label: '💻 Old Laptops/PC', next: 'indiv_loc' },
      { label: '❄️ AC / Fridge / TV', next: 'indiv_loc' },
      { label: '🔌 Cables / Small Items', next: 'indiv_warning' }
    ]
  },
  indiv_warning: {
    message: () => "For small loose items, we charge a nominal convenience fee unless you have other large items. Do you want to proceed?",
    type: 'options',
    options: [
      { label: 'Yes, Proceed', next: 'indiv_loc' },
      { label: 'No, I\'ll drop off', next: 'drop_off_info' }
    ]
  },
  drop_off_info: {
    message: () => "You can drop off small e-waste at our Kharadi or Andheri centers for free! Need the address?",
    type: 'options',
    options: [
      { label: 'Get Address', next: 'dealer_end' }, // Reusing generic end
      { label: 'Start Over', next: 'start' }
    ]
  },
  indiv_loc: {
    message: () => "Which area are you located in? (e.g. Wakad, Pune or Bandra, Mumbai)",
    type: 'input',
    field: 'location',
    placeholder: 'Area name...',
    validation: (val) => val.length > 2 || "Please enter a valid area.",
    next: 'indiv_end'
  },
  indiv_end: {
    message: () => "Okay! Our pickup team is active in your area. Click to schedule.",
    type: 'end'
  },

  // --- Dealer Flow ---
  dealer_end: {
    message: () => "Great! We are always looking for partners. Let's connect on WhatsApp.",
    type: 'end'
  }
}

// Helpers to get current step config
const getCurrentStepConfig = (stepKey) => {
  return chatFlow[stepKey] || {}
}

const currentStepData = computed(() => {
  return getCurrentStepConfig(currentStep.value)
})

// Computed WhatsApp Link
const whatsappLink = computed(() => {
  const phone = '917507078198'
  let text = ''
  const data = collectedData.value

  if (currentStep.value === 'corp_end') {
    text = `*B2B Lead - ${data.userName}*\nItems: ${data.assetType}\nQty: ${data.quantity}\nPhone: ${data.phone}`
  } else if (currentStep.value === 'indiv_end') {
    text = `*Home Pickup - ${data.userName}*\nItems: ${data.itemType}\nArea: ${data.location}`
  } else if (currentStep.value === 'dealer_end') {
    text = `*Partner/General Inquiry*\nFrom: ${data.userName || 'Guest'}`
  }

  return `https://wa.me/${phone}?text=${encodeURIComponent(text)}`
})

// --- Methods ---

const toggleChat = () => {
  isOpen.value = !isOpen.value
  if (isOpen.value && messages.value.length === 0) {
    processStep('start')
  }
}

const resetChat = () => {
  messages.value = []
  collectedData.value = {}
  history.value = []
  errorMessage.value = ''
  processStep('start')
}

const goBack = () => {
  if (history.value.length > 1) {
    history.value.pop() // Remove current
    const prevStep = history.value.pop() // Get previous
    
    // Remove last 2 messages (Bot question + User answer)
    messages.value.pop()
    messages.value.pop()
    
    processStep(prevStep, false) // Don't push to history again immediately inside processStep
  }
}

const processStep = async (stepKey, pushToHistory = true) => {
  if (pushToHistory) history.value.push(stepKey)
  currentStep.value = stepKey
  
  const stepConfig = getCurrentStepConfig(stepKey)
  if (!stepConfig) return

  isTyping.value = true
  await scrollToBottom()

  // Calculate delay based on text length (Natural reading speed)
  const messageText = typeof stepConfig.message === 'function' ? stepConfig.message(collectedData.value) : stepConfig.message
  const delay = Math.min(Math.max(messageText.length * 20, 600), 1500)

  setTimeout(async () => { // Use async here to allow await scrollToBottom inside
    isTyping.value = false
    messages.value.push({
      sender: 'bot',
      text: messageText,
      time: getCurrentTime()
    })
    await scrollToBottom()
    
    // Auto focus input if needed
    if (stepConfig.type === 'input') {
      nextTick(() => textInput.value?.focus())
    }
  }, delay)
}

const handleOption = (option) => {
  messages.value.push({ sender: 'user', text: option.label, time: getCurrentTime() })
  
  if (currentStepData.value.field) {
    collectedData.value[currentStepData.value.field] = option.label
  }
  
  processStep(option.next)
}

const handleInput = () => {
  errorMessage.value = ''
  const val = userInput.value.trim()
  
  // Validation
  if (currentStepData.value.validation) {
    const valid = currentStepData.value.validation(val)
    if (valid !== true) {
      errorMessage.value = valid
      return
    }
  }

  messages.value.push({ sender: 'user', text: val, time: getCurrentTime() })
  
  if (currentStepData.value.field) {
    collectedData.value[currentStepData.value.field] = val
  }

  userInput.value = ''
  processStep(currentStepData.value.next)
}

const scrollToBottom = async () => {
  await nextTick()
  if (messagesContainer.value) {
    messagesContainer.value.scrollTop = messagesContainer.value.scrollHeight
  }
}

const getCurrentTime = () => {
  return new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })
}

// Auto-open logic (optional)
onMounted(() => {
  setTimeout(() => {
    if (!isOpen.value && messages.value.length === 0) {
      // We can play a sound here if needed
    }
  }, 3000)
})
</script>

<style scoped>
.slide-fade-enter-active,
.slide-fade-leave-active {
  transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
}

.slide-fade-enter-from,
.slide-fade-leave-to {
  transform: translateY(20px) scale(0.95);
  opacity: 0;
}

/* Custom Scrollbar */
::-webkit-scrollbar {
  width: 6px;
}
::-webkit-scrollbar-track {
  background: transparent;
}
::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 10px;
}
::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

.arrow-right::after {
  content: " ";
  position: absolute;
  top: 50%;
  left: 100%; /* To the right of the tooltip */
  margin-top: -5px;
  border-width: 5px;
  border-style: solid;
  border-color: transparent transparent transparent #111827;
}
</style>