<template>
  <section id="features" class="py-20 bg-white">
    <div class="container mx-auto px-4">
      <div class="text-center mb-16">
        <h2 class="text-4xl md:text-5xl font-bold text-gray-900 mb-6">
          Complete Maintenance Management
        </h2>
        <p class="text-xl text-gray-600 max-w-3xl mx-auto">
          From scheduling to analytics, Preventence provides everything you need to transform 
          your maintenance operations and achieve operational excellence.
        </p>
      </div>
      
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <!-- Automated Scheduling -->
        <div class="group p-8 rounded-2xl bg-gradient-to-br from-blue-50 to-blue-100 hover:shadow-xl transition-all duration-300">
          <div class="w-16 h-16 bg-primary rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform duration-300">
            <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path>
            </svg>
          </div>
          <h3 class="text-2xl font-bold text-gray-900 mb-4">Smart Scheduling</h3>
          <p class="text-gray-600 mb-4">
            Time-based maintenance (TBM) with automated task planning and intelligent assignment based on technician availability and expertise.
          </p>
          <ul class="text-sm text-gray-500 space-y-2">
            <li>• Automated workflow generation</li>
            <li>• Resource optimization</li>
            <li>• Priority-based scheduling</li>
          </ul>
        </div>
        
        <!-- Real-time Tracking -->
        <div class="group p-8 rounded-2xl bg-gradient-to-br from-green-50 to-green-100 hover:shadow-xl transition-all duration-300">
          <div class="w-16 h-16 bg-green-600 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform duration-300">
            <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
            </svg>
          </div>
          <h3 class="text-2xl font-bold text-gray-900 mb-4">Live Analytics</h3>
          <p class="text-gray-600 mb-4">
            Monitor OEE, shift-wise production, and downtime with real-time dashboards that provide actionable insights for continuous improvement.
          </p>
          <ul class="text-sm text-gray-500 space-y-2">
            <li>• Real-time KPI monitoring</li>
            <li>• Performance analytics</li>
            <li>• Downtime tracking</li>
          </ul>
        </div>
        
        <!-- Digital Checklists -->
        <div class="group p-8 rounded-2xl bg-gradient-to-br from-purple-50 to-purple-100 hover:shadow-xl transition-all duration-300">
          <div class="w-16 h-16 bg-purple-600 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform duration-300">
            <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
            </svg>
          </div>
          <h3 class="text-2xl font-bold text-gray-900 mb-4">Digital SOPs</h3>
          <p class="text-gray-600 mb-4">
            Create comprehensive checklists with tasks, frequencies, and SOP compliance goals to ensure consistent maintenance quality.
          </p>
          <ul class="text-sm text-gray-500 space-y-2">
            <li>• Customizable checklists</li>
            <li>• Compliance tracking</li>
            <li>• Quality assurance</li>
          </ul>
        </div>
        
        <!-- Asset Management -->
        <div class="group p-8 rounded-2xl bg-gradient-to-br from-orange-50 to-orange-100 hover:shadow-xl transition-all duration-300">
          <div class="w-16 h-16 bg-orange-600 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform duration-300">
            <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z"></path>
            </svg>
          </div>
          <h3 class="text-2xl font-bold text-gray-900 mb-4">Asset Intelligence</h3>
          <p class="text-gray-600 mb-4">
            Complete machine tracking with solution IDs, versions, and maintenance history to optimize asset performance and lifecycle.
          </p>
          <ul class="text-sm text-gray-500 space-y-2">
            <li>• Equipment lifecycle tracking</li>
            <li>• Version management</li>
            <li>• Maintenance history</li>
          </ul>
        </div>
        
        <!-- Team Management -->
        <div class="group p-8 rounded-2xl bg-gradient-to-br from-teal-50 to-teal-100 hover:shadow-xl transition-all duration-300">
          <div class="w-16 h-16 bg-teal-600 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform duration-300">
            <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197m13.5-9a2.5 2.5 0 11-5 0 2.5 2.5 0 015 0z"></path>
            </svg>
          </div>
          <h3 class="text-2xl font-bold text-gray-900 mb-4">Role-Based Access</h3>
          <p class="text-gray-600 mb-4">
            Manage users with role-based permissions for Admin, Supervisor, and Technician levels with department-specific access controls.
          </p>
          <ul class="text-sm text-gray-500 space-y-2">
            <li>• Multi-level permissions</li>
            <li>• Department organization</li>
            <li>• Access control</li>
          </ul>
        </div>
        
        <!-- Inventory Management -->
        <div class="group p-8 rounded-2xl bg-gradient-to-br from-indigo-50 to-indigo-100 hover:shadow-xl transition-all duration-300">
          <div class="w-16 h-16 bg-indigo-600 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform duration-300">
            <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"></path>
            </svg>
          </div>
          <h3 class="text-2xl font-bold text-gray-900 mb-4">Smart Inventory</h3>
          <p class="text-gray-600 mb-4">
            Track spare parts and modules by ID, version, and type with automated linking to machines for streamlined maintenance operations.
          </p>
          <ul class="text-sm text-gray-500 space-y-2">
            <li>• Parts tracking</li>
            <li>• Version control</li>
            <li>• Machine linking</li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.bg-primary {
  background-color: var(--color-primary);
}
</style>