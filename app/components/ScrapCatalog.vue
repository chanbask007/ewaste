<template>
  <section id="catalog" class="py-20 bg-white">
    <div class="container mx-auto px-4">
      <div class="text-center mb-16">
        <span class="text-green-600 font-semibold tracking-wide uppercase text-sm">What We Buy</span>
        <h2 class="text-3xl md:text-4xl font-bold text-gray-900 mt-2 mb-4">We Accept All Electronic Scrap</h2>
        <p class="text-gray-600 max-w-2xl mx-auto">
          Get the best market price for your old electronics. We handle everything from IT assets to heavy industrial machinery.
        </p>
      </div>

      <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
        <div v-for="(item, index) in items" :key="index" class="group relative bg-gray-50 rounded-xl p-6 hover:bg-white hover:shadow-xl transition-all duration-300 border border-gray-100 hover:border-green-200">
          <div class="h-16 w-16 bg-white rounded-full flex items-center justify-center mb-4 shadow-sm group-hover:scale-110 transition-transform duration-300 text-green-600">
            <!-- Dynamic Icon -->
            <component :is="item.icon" class="w-8 h-8" />
          </div>
          <h3 class="text-lg font-bold text-gray-900 mb-2">{{ item.title }}</h3>
          <p class="text-sm text-gray-500">{{ item.desc }}</p>
          
          <div class="absolute top-4 right-4 opacity-0 group-hover:opacity-100 transition-opacity">
            <span class="bg-green-100 text-green-800 text-xs px-2 py-1 rounded-full font-medium">Best Price</span>
          </div>
        </div>
      </div>
      
      <div class="mt-12 text-center">
        <p class="text-gray-500 mb-4">Have something else?</p>
        <button class="text-green-600 font-semibold hover:text-green-800 flex items-center justify-center mx-auto space-x-2">
          <span>View Full Rate Card</span>
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"></path></svg>
        </button>
      </div>
    </div>
  </section>
</template>

<script setup>
const items = [
  {
    title: 'IT Assets',
    desc: 'Desktops, Laptops, Monitors, Keyboards, Mice.',
    icon: 'svg-computer'
  },
  {
    title: 'Mobile Devices',
    desc: 'Smartphones, Tablets, PDAs, Landlines.',
    icon: 'svg-mobile'
  },
  {
    title: 'Servers & Network',
    desc: 'Racks, Switches, Routers, Cables, Server Boards.',
    icon: 'svg-server'
  },
  {
    title: 'Heavy Appliances',
    desc: 'AC Units, Fridges, Washing Machines, Motors.',
    icon: 'svg-appliance'
  },
  {
    title: 'Batteries / UPS',
    desc: 'Lead-acid batteries, UPS units, Inverters.',
    icon: 'svg-battery'
  },
  {
    title: 'Office Equipment',
    desc: 'Printers, Scanners, Photocopiers, Shredders.',
    icon: 'svg-printer'
  },
  {
    title: 'Industrial Scrap',
    desc: 'Machinery, Control Panels, Transformers, Wire.',
    icon: 'svg-industrial'
  },
  {
    title: 'Consumer Electronics',
    desc: 'TVs, Microwaves, Audio Systems, Cameras.',
    icon: 'svg-consumer'
  }
]
</script>

<script>
// Defining simple functional components for the icons to avoid external dependencies
import { h } from 'vue'

const SvgIcon = (props, context) => {
   const path = props.d
   return h('svg', { 
     xmlns: "http://www.w3.org/2000/svg", 
     fill: "none", 
     viewBox: "0 0 24 24", 
     stroke: "currentColor", 
     class: context.attrs.class 
   }, [
     h('path', { 'stroke-linecap': "round", 'stroke-linejoin': "round", 'stroke-width': "2", d: path })
   ])
}

export default {
  components: {
    'svg-computer': (props, ctx) => h(SvgIcon, { ...props, d: "M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" }, ctx),
    'svg-mobile': (props, ctx) => h(SvgIcon, { ...props, d: "M12 18h.01M8 21h8a2 2 0 002-2V5a2 2 0 00-2-2H8a2 2 0 00-2 2v14a2 2 0 002 2z" }, ctx),
    'svg-server': (props, ctx) => h(SvgIcon, { ...props, d: "M5 12h14M5 12a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v4a2 2 0 01-2 2M5 12a2 2 0 00-2 2v4a2 2 0 002 2h14a2 2 0 002-2v-4a2 2 0 00-2-2m-2-4h.01M17 16h.01" }, ctx),
    'svg-appliance': (props, ctx) => h(SvgIcon, { ...props, d: "M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10" }, ctx),
    'svg-battery': (props, ctx) => h(SvgIcon, { ...props, d: "M13 10V3L4 14h7v7l9-11h-7z" }, ctx),
    'svg-printer': (props, ctx) => h(SvgIcon, { ...props, d: "M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z" }, ctx),
    'svg-industrial': (props, ctx) => h(SvgIcon, { ...props, d: "M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" }, ctx),
    'svg-consumer': (props, ctx) => h(SvgIcon, { ...props, d: "M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z" }, ctx),
  }
}
</script>