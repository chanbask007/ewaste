<template>
  <section id="capabilities" class="py-20 bg-gray-50">
    <div class="container mx-auto px-4">
      <div class="text-center mb-16">
        <h2 class="text-4xl md:text-5xl font-bold text-gray-900 mb-6">
          Powerful Capabilities for Modern Manufacturing
        </h2>
        <p class="text-xl text-gray-600 max-w-3xl mx-auto">
          Preventence delivers enterprise-grade functionality to streamline every aspect 
          of your maintenance operations with cutting-edge technology.
        </p>
      </div>
      
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-center mb-20">
        <!-- Dashboard Preview -->
        <div class="order-2 lg:order-1">
          <div class="bg-white rounded-2xl shadow-2xl p-8 transform rotate-3 hover:rotate-0 transition-transform duration-500">
            <div class="bg-primary-dark rounded-lg p-4 mb-6">
              <div class="flex items-center justify-between mb-4">
                <h3 class="text-white font-bold text-lg">Live Operations Dashboard</h3>
                <div class="flex space-x-2">
                  <div class="w-3 h-3 bg-green-400 rounded-full animate-pulse"></div>
                  <div class="w-3 h-3 bg-yellow-400 rounded-full"></div>
                  <div class="w-3 h-3 bg-red-400 rounded-full"></div>
                </div>
              </div>
              
              <!-- Mock Dashboard Content -->
              <div class="grid grid-cols-3 gap-4 mb-4">
                <div class="bg-white/10 rounded-lg p-3">
                  <div class="text-blue-200 text-xs">OEE Score</div>
                  <div class="text-white font-bold text-xl">94.2%</div>
                </div>
                <div class="bg-white/10 rounded-lg p-3">
                  <div class="text-blue-200 text-xs">Active Tasks</div>
                  <div class="text-white font-bold text-xl">23</div>
                </div>
                <div class="bg-white/10 rounded-lg p-3">
                  <div class="text-blue-200 text-xs">Machines</div>
                  <div class="text-white font-bold text-xl">142/150</div>
                </div>
              </div>
              
              <!-- Progress Bars -->
              <div class="space-y-3">
                <div>
                  <div class="flex justify-between text-blue-200 text-xs mb-1">
                    <span>Scheduled Maintenance</span>
                    <span>78%</span>
                  </div>
                  <div class="bg-white/20 rounded-full h-2">
                    <div class="bg-primary rounded-full h-2" style="width: 78%"></div>
                  </div>
                </div>
                <div>
                  <div class="flex justify-between text-blue-200 text-xs mb-1">
                    <span>Parts Inventory</span>
                    <span>92%</span>
                  </div>
                  <div class="bg-white/20 rounded-full h-2">
                    <div class="bg-green-400 rounded-full h-2" style="width: 92%"></div>
                  </div>
                </div>
              </div>
            </div>
            
            <!-- Task List Preview -->
            <div class="space-y-3">
              <div class="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
                <div class="flex items-center space-x-3">
                  <div class="w-4 h-4 bg-green-500 rounded-full"></div>
                  <div>
                    <div class="font-medium text-sm">Conveyor Belt Inspection</div>
                    <div class="text-gray-500 text-xs">Line 3 • Due in 2 hours</div>
                  </div>
                </div>
                <span class="text-xs bg-green-100 text-green-700 px-2 py-1 rounded-full">High Priority</span>
              </div>
              <div class="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
                <div class="flex items-center space-x-3">
                  <div class="w-4 h-4 bg-yellow-500 rounded-full"></div>
                  <div>
                    <div class="font-medium text-sm">Pump Maintenance</div>
                    <div class="text-gray-500 text-xs">Zone A • Scheduled for tomorrow</div>
                  </div>
                </div>
                <span class="text-xs bg-yellow-100 text-yellow-700 px-2 py-1 rounded-full">Medium</span>
              </div>
            </div>
          </div>
        </div>
        
        <div class="order-1 lg:order-2">
          <h3 class="text-3xl font-bold text-gray-900 mb-6">
            Real-Time Visibility & Control
          </h3>
          <p class="text-lg text-gray-600 mb-8">
            Get complete visibility into your maintenance operations with live dashboards, 
            automated alerts, and comprehensive analytics that drive data-driven decisions.
          </p>
          
          <div class="space-y-6">
            <div class="flex items-start space-x-4">
              <div class="w-12 h-12 bg-primary rounded-xl flex items-center justify-center flex-shrink-0">
                <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
                </svg>
              </div>
              <div>
                <h4 class="font-bold text-lg text-gray-900 mb-2">Instant Notifications</h4>
                <p class="text-gray-600">Automated alerts for task assignments, equipment failures, and maintenance deadlines keep your team proactive.</p>
              </div>
            </div>
            
            <div class="flex items-start space-x-4">
              <div class="w-12 h-12 bg-primary rounded-xl flex items-center justify-center flex-shrink-0">
                <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
                </svg>
              </div>
              <div>
                <h4 class="font-bold text-lg text-gray-900 mb-2">Performance Analytics</h4>
                <p class="text-gray-600">Track KPIs, identify trends, and optimize maintenance schedules with comprehensive reporting and analytics.</p>
              </div>
            </div>
            
            <div class="flex items-start space-x-4">
              <div class="w-12 h-12 bg-primary rounded-xl flex items-center justify-center flex-shrink-0">
                <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"></path>
                </svg>
              </div>
              <div>
                <h4 class="font-bold text-lg text-gray-900 mb-2">Enterprise Security</h4>
                <p class="text-gray-600">Role-based access controls and secure data management ensure your critical maintenance data stays protected.</p>
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Core Modules -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
        <div class="text-center group">
          <div class="w-20 h-20 bg-gradient-to-br from-blue-500 to-primary rounded-2xl flex items-center justify-center mx-auto mb-4 group-hover:scale-110 transition-transform duration-300">
            <svg class="w-10 h-10 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v6a2 2 0 002 2h2m0 0h2m-2 0v4a2 2 0 002 2h2a2 2 0 002-2v-4m0 0h2a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 012 2v2a2 2 0 01-2 2H7a2 2 0 01-2-2V7a2 2 0 012-2h2z"></path>
            </svg>
          </div>
          <h4 class="font-bold text-lg text-gray-900 mb-2">Task Management</h4>
          <p class="text-gray-600 text-sm">Assign, track, and complete maintenance tasks with detailed logging and photo documentation.</p>
        </div>
        
        <div class="text-center group">
          <div class="w-20 h-20 bg-gradient-to-br from-green-500 to-green-600 rounded-2xl flex items-center justify-center mx-auto mb-4 group-hover:scale-110 transition-transform duration-300">
            <svg class="w-10 h-10 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path>
            </svg>
          </div>
          <h4 class="font-bold text-lg text-gray-900 mb-2">Maintenance Logs</h4>
          <p class="text-gray-600 text-sm">Generate comprehensive reports with maintenance history, downtime statistics, and compliance records.</p>
        </div>
        
        <div class="text-center group">
          <div class="w-20 h-20 bg-gradient-to-br from-purple-500 to-purple-600 rounded-2xl flex items-center justify-center mx-auto mb-4 group-hover:scale-110 transition-transform duration-300">
            <svg class="w-10 h-10 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"></path>
            </svg>
          </div>
          <h4 class="font-bold text-lg text-gray-900 mb-2">Operator Management</h4>
          <p class="text-gray-600 text-sm">Organize operators by department with photos, skills tracking, and advanced filtering capabilities.</p>
        </div>
        
        <div class="text-center group">
          <div class="w-20 h-20 bg-gradient-to-br from-orange-500 to-red-500 rounded-2xl flex items-center justify-center mx-auto mb-4 group-hover:scale-110 transition-transform duration-300">
            <svg class="w-10 h-10 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4m0 4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
            </svg>
          </div>
          <h4 class="font-bold text-lg text-gray-900 mb-2">Emergency Response</h4>
          <p class="text-gray-600 text-sm">Log ad-hoc and emergency maintenance with rapid response protocols and breakdown management.</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.bg-primary {
  background-color: var(--color-primary);
}

.bg-primary-dark {
  background-color: var(--color-primary-dark);
}

.from-blue-500 {
  --tw-gradient-from: #3b82f6;
}

.to-primary {
  --tw-gradient-to: var(--color-primary);
}
</style>