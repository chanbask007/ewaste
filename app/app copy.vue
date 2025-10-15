<template>
  <div class="min-h-screen bg-gray-50">
    <!-- Header -->
    <header class="bg-white shadow-sm sticky top-0 z-50">
      <nav class="container mx-auto px-4 py-4">
        <div class="flex items-center justify-between">
          <!-- Logo -->
          <div class="flex items-center space-x-2">
            <div class="w-10 h-10 bg-blue-600 rounded-lg flex items-center justify-center">
              <span class="text-white font-bold text-lg">P</span>
            </div>
            <span class="text-xl font-bold text-gray-900">Preventence</span>
          </div>
          
          <!-- Desktop Navigation -->
          <div class="hidden md:flex items-center space-x-8">
            <a href="#features" class="text-gray-600 hover:text-blue-600 transition-colors">Features</a>
            <a href="#capabilities" class="text-gray-600 hover:text-blue-600 transition-colors">Capabilities</a>
            <a href="#customers" class="text-gray-600 hover:text-blue-600 transition-colors">Industries</a>
            <a href="#benefits" class="text-gray-600 hover:text-blue-600 transition-colors">Benefits</a>
          </div>
          
          <!-- CTA Buttons -->
          <div class="flex items-center space-x-4">
            <button class="text-blue-600 hover:text-blue-800 transition-colors font-medium">
              Sign In
            </button>
            <button class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-2 rounded-lg font-medium transition-colors">
              Get Started
            </button>
          </div>
          
          <!-- Mobile Menu Button -->
          <button class="md:hidden text-gray-600" @click="toggleMobileMenu">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
            </svg>
          </button>
        </div>
        
        <!-- Mobile Menu -->
        <div v-if="mobileMenuOpen" class="md:hidden mt-4 pb-4 border-t border-gray-200 pt-4">
          <div class="flex flex-col space-y-3">
            <a href="#features" class="text-gray-600 hover:text-blue-600 transition-colors" @click="closeMobileMenu">Features</a>
            <a href="#capabilities" class="text-gray-600 hover:text-blue-600 transition-colors" @click="closeMobileMenu">Capabilities</a>
            <a href="#customers" class="text-gray-600 hover:text-blue-600 transition-colors" @click="closeMobileMenu">Industries</a>
            <a href="#benefits" class="text-gray-600 hover:text-blue-600 transition-colors" @click="closeMobileMenu">Benefits</a>
            <div class="flex flex-col space-y-2 pt-2">
              <button class="text-blue-600 hover:text-blue-800 transition-colors font-medium text-left">
                Sign In
              </button>
              <button class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-2 rounded-lg font-medium transition-colors">
                Get Started
              </button>
            </div>
          </div>
        </div>
      </nav>
    </header>
    
    <!-- Hero Section -->
    <section class="bg-gradient-to-br from-blue-900 via-blue-700 to-blue-900 text-white py-20 overflow-hidden relative">
      <!-- Background Pattern -->
      <div class="absolute inset-0 opacity-10">
        <div class="absolute top-0 right-0 w-1/3 h-full">
          <svg viewBox="0 0 200 200" class="w-full h-full">
            <defs>
              <pattern id="gears" patternUnits="userSpaceOnUse" width="40" height="40">
                <circle cx="20" cy="20" r="15" fill="none" stroke="currentColor" stroke-width="2"/>
                <circle cx="20" cy="20" r="8" fill="none" stroke="currentColor" stroke-width="1"/>
                <path d="M20,5 L22,8 L18,8 Z M35,20 L32,22 L32,18 Z M20,35 L18,32 L22,32 Z M5,20 L8,18 L8,22 Z" fill="currentColor"/>
              </pattern>
            </defs>
            <rect width="100%" height="100%" fill="url(#gears)"/>
          </svg>
        </div>
      </div>
      
      <div class="container mx-auto px-4 relative z-10">
        <div class="max-w-4xl">
          <div class="mb-6">
            <span class="inline-block bg-white/20 text-white px-4 py-2 rounded-full text-sm font-medium mb-6">
              Advanced Preventive Maintenance Platform
            </span>
          </div>
          
          <h1 class="text-5xl md:text-6xl font-bold leading-tight mb-6">
            Minimize Downtime,<br>
            <span class="text-transparent bg-clip-text bg-gradient-to-r from-blue-200 to-white">
              Maximize Reliability
            </span>
          </h1>
          
          <p class="text-xl md:text-2xl text-blue-100 mb-8 leading-relaxed max-w-3xl">
            Preventence empowers industrial teams to automate maintenance workflows, 
            track assets in real-time, and extend equipment life through intelligent scheduling and analytics.
          </p>
          
          <div class="flex flex-col sm:flex-row gap-4 mb-12">
            <button class="bg-white text-blue-800 px-8 py-4 rounded-lg font-semibold text-lg hover:bg-blue-50 transition-all duration-300 shadow-lg hover:shadow-xl">
              Start Free Trial
            </button>
            <button class="border-2 border-white text-white px-8 py-4 rounded-lg font-semibold text-lg hover:bg-white hover:text-blue-800 transition-all duration-300">
              Watch Demo
            </button>
          </div>
          
          <!-- Key Stats -->
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div>
              <div class="text-3xl font-bold mb-2">99.9%</div>
              <div class="text-blue-200 text-sm">Uptime Achieved</div>
            </div>
            <div>
              <div class="text-3xl font-bold mb-2">50%</div>
              <div class="text-blue-200 text-sm">Downtime Reduction</div>
            </div>
            <div>
              <div class="text-3xl font-bold mb-2">30%</div>
              <div class="text-blue-200 text-sm">Cost Savings</div>
            </div>
            <div>
              <div class="text-3xl font-bold mb-2">24/7</div>
              <div class="text-blue-200 text-sm">Real-time Monitoring</div>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Floating Cards Animation -->
      <div class="hidden lg:block absolute right-10 top-1/2 transform -translate-y-1/2">
        <div class="relative">
          <!-- Dashboard Preview Card -->
          <div class="bg-white/10 backdrop-blur-sm rounded-2xl p-6 w-80 hero-float">
            <div class="flex items-center justify-between mb-4">
              <h3 class="text-white font-semibold">Live Dashboard</h3>
              <div class="w-3 h-3 bg-green-400 rounded-full animate-pulse"></div>
            </div>
            <div class="space-y-3">
              <div class="flex justify-between items-center">
                <span class="text-blue-200">Active Machines</span>
                <span class="text-white font-bold">142/150</span>
              </div>
              <div class="flex justify-between items-center">
                <span class="text-blue-200">Pending Tasks</span>
                <span class="text-white font-bold">23</span>
              </div>
              <div class="flex justify-between items-center">
                <span class="text-blue-200">OEE Score</span>
                <span class="text-green-400 font-bold">94.2%</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
    
    <!-- Features Overview Section -->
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
            <div class="w-16 h-16 bg-blue-600 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform duration-300">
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
    
    <!-- Product Capabilities Section -->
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
              <div class="bg-blue-900 rounded-lg p-4 mb-6">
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
                      <div class="bg-blue-600 rounded-full h-2" style="width: 78%"></div>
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
                <div class="w-12 h-12 bg-blue-600 rounded-xl flex items-center justify-center flex-shrink-0">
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
                <div class="w-12 h-12 bg-blue-600 rounded-xl flex items-center justify-center flex-shrink-0">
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
                <div class="w-12 h-12 bg-blue-600 rounded-xl flex items-center justify-center flex-shrink-0">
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
            <div class="w-20 h-20 bg-gradient-to-br from-blue-500 to-blue-600 rounded-2xl flex items-center justify-center mx-auto mb-4 group-hover:scale-110 transition-transform duration-300">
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
    
    <!-- Target Customers Section -->
    <section id="customers" class="py-20 bg-white">
      <div class="container mx-auto px-4">
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl font-bold text-gray-900 mb-6">
            Built for Industrial Excellence
          </h2>
          <p class="text-xl text-gray-600 max-w-3xl mx-auto">
            Preventence serves the most demanding industrial environments, from manufacturing 
            plants to service providers, delivering reliability at scale.
          </p>
        </div>
        
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 mb-20">
          <!-- Manufacturing Plants -->
          <div class="group">
            <div class="bg-gradient-to-br from-blue-50 to-blue-100 rounded-2xl p-8 text-center hover:shadow-xl transition-all duration-300 group-hover:-translate-y-2">
              <div class="w-20 h-20 bg-blue-600 rounded-2xl flex items-center justify-center mx-auto mb-6 group-hover:scale-110 transition-transform duration-300">
                <svg class="w-10 h-10 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z"></path>
                </svg>
              </div>
              <h3 class="text-2xl font-bold text-gray-900 mb-4">Manufacturing Plants</h3>
              <p class="text-gray-600 mb-4">
                Large-scale production facilities requiring systematic preventive maintenance to ensure continuous operations and optimal equipment performance.
              </p>
              <div class="text-sm text-gray-500 space-y-2">
                <div class="flex items-center justify-center space-x-2">
                  <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"></path>
                  </svg>
                  <span>High-volume production lines</span>
                </div>
                <div class="flex items-center justify-center space-x-2">
                  <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"></path>
                  </svg>
                  <span>Complex machinery ecosystems</span>
                </div>
              </div>
            </div>
          </div>
          
          <!-- Industrial Shopfloors -->
          <div class="group">
            <div class="bg-gradient-to-br from-green-50 to-green-100 rounded-2xl p-8 text-center hover:shadow-xl transition-all duration-300 group-hover:-translate-y-2">
              <div class="w-20 h-20 bg-green-600 rounded-2xl flex items-center justify-center mx-auto mb-6 group-hover:scale-110 transition-transform duration-300">
                <svg class="w-10 h-10 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"></path>
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path>
                </svg>
              </div>
              <h3 class="text-2xl font-bold text-gray-900 mb-4">Industrial Shopfloors</h3>
              <p class="text-gray-600 mb-4">
                Dynamic production environments with diverse equipment requiring coordinated maintenance scheduling and real-time monitoring capabilities.
              </p>
              <div class="text-sm text-gray-500 space-y-2">
                <div class="flex items-center justify-center space-x-2">
                  <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"></path>
                  </svg>
                  <span>Multi-station operations</span>
                </div>
                <div class="flex items-center justify-center space-x-2">
                  <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"></path>
                  </svg>
                  <span>Flexible production workflows</span>
                </div>
              </div>
            </div>
          </div>
          
          <!-- Equipment-Centric Warehouses -->
          <div class="group">
            <div class="bg-gradient-to-br from-orange-50 to-orange-100 rounded-2xl p-8 text-center hover:shadow-xl transition-all duration-300 group-hover:-translate-y-2">
              <div class="w-20 h-20 bg-orange-600 rounded-2xl flex items-center justify-center mx-auto mb-6 group-hover:scale-110 transition-transform duration-300">
                <svg class="w-10 h-10 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"></path>
                </svg>
              </div>
              <h3 class="text-2xl font-bold text-gray-900 mb-4">Warehouse Operations</h3>
              <p class="text-gray-600 mb-4">
                Automated warehouses with material handling equipment, conveyor systems, and robotic solutions requiring precise maintenance coordination.
              </p>
              <div class="text-sm text-gray-500 space-y-2">
                <div class="flex items-center justify-center space-x-2">
                  <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"></path>
                  </svg>
                  <span>Automated material handling</span>
                </div>
                <div class="flex items-center justify-center space-x-2">
                  <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"></path>
                  </svg>
                  <span>Conveyor & robotic systems</span>
                </div>
              </div>
            </div>
          </div>
          
          <!-- Service Providers -->
          <div class="group">
            <div class="bg-gradient-to-br from-purple-50 to-purple-100 rounded-2xl p-8 text-center hover:shadow-xl transition-all duration-300 group-hover:-translate-y-2">
              <div class="w-20 h-20 bg-purple-600 rounded-2xl flex items-center justify-center mx-auto mb-6 group-hover:scale-110 transition-transform duration-300">
                <svg class="w-10 h-10 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2-2v2m8 0V6a2 2 0 012 2v6a2 2 0 01-2 2H6a2 2 0 01-2-2V8a2 2 0 012-2V6"></path>
                </svg>
              </div>
              <h3 class="text-2xl font-bold text-gray-900 mb-4">Service Providers</h3>
              <p class="text-gray-600 mb-4">
                Maintenance contractors and service companies managing multiple client facilities with diverse equipment and scheduling requirements.
              </p>
              <div class="text-sm text-gray-500 space-y-2">
                <div class="flex items-center justify-center space-x-2">
                  <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"></path>
                  </svg>
                  <span>Multi-client management</span>
                </div>
                <div class="flex items-center justify-center space-x-2">
                  <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"></path>
                  </svg>
                  <span>Diverse equipment portfolio</span>
                </div>
              </div>
            </div>
          </div>
        </div>
        
        <!-- Use Cases Section -->
        <div class="bg-gray-50 rounded-3xl p-12">
          <div class="text-center mb-12">
            <h3 class="text-3xl font-bold text-gray-900 mb-4">
              Real-World Impact Across Industries
            </h3>
            <p class="text-lg text-gray-600 max-w-2xl mx-auto">
              See how leading organizations achieve operational excellence with Preventence
            </p>
          </div>
          
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Automotive Manufacturing -->
            <div class="bg-white rounded-2xl p-8 shadow-lg">
              <div class="flex items-center mb-6">
                <div class="w-12 h-12 bg-blue-100 rounded-xl flex items-center justify-center mr-4">
                  <svg class="w-6 h-6 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path>
                  </svg>
                </div>
                <div>
                  <h4 class="font-bold text-lg text-gray-900">Automotive Assembly</h4>
                  <p class="text-sm text-gray-500">Production Line Optimization</p>
                </div>
              </div>
              <p class="text-gray-600 mb-4">
                "Preventence helped us reduce unplanned downtime by 45% and increase OEE from 78% to 94% across our assembly lines."
              </p>
              <div class="flex items-center justify-between text-sm">
                <span class="text-gray-500">Detroit Manufacturing</span>
                <div class="flex items-center space-x-2">
                  <span class="text-green-600 font-semibold">+16% OEE</span>
                </div>
              </div>
            </div>
            
            <!-- Food Processing -->
            <div class="bg-white rounded-2xl p-8 shadow-lg">
              <div class="flex items-center mb-6">
                <div class="w-12 h-12 bg-green-100 rounded-xl flex items-center justify-center mr-4">
                  <svg class="w-6 h-6 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                  </svg>
                </div>
                <div>
                  <h4 class="font-bold text-lg text-gray-900">Food Processing</h4>
                  <p class="text-sm text-gray-500">Compliance & Safety</p>
                </div>
              </div>
              <p class="text-gray-600 mb-4">
                "Digital checklists and automated compliance tracking helped us achieve 100% audit success rate and reduce safety incidents."
              </p>
              <div class="flex items-center justify-between text-sm">
                <span class="text-gray-500">AgriCorp Foods</span>
                <div class="flex items-center space-x-2">
                  <span class="text-green-600 font-semibold">100% Compliance</span>
                </div>
              </div>
            </div>
            
            <!-- Logistics -->
            <div class="bg-white rounded-2xl p-8 shadow-lg">
              <div class="flex items-center mb-6">
                <div class="w-12 h-12 bg-orange-100 rounded-xl flex items-center justify-center mr-4">
                  <svg class="w-6 h-6 text-orange-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"></path>
                  </svg>
                </div>
                <div>
                  <h4 class="font-bold text-lg text-gray-900">Logistics Center</h4>
                  <p class="text-sm text-gray-500">Equipment Reliability</p>
                </div>
              </div>
              <p class="text-gray-600 mb-4">
                "Automated maintenance scheduling for our conveyor systems reduced breakdown incidents by 60% and improved throughput."
              </p>
              <div class="flex items-center justify-between text-sm">
                <span class="text-gray-500">Global Logistics Hub</span>
                <div class="flex items-center space-x-2">
                  <span class="text-green-600 font-semibold">-60% Breakdowns</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
    
    <!-- Benefits Section -->
    <section id="benefits" class="py-20 bg-gradient-to-br from-blue-900 via-blue-700 to-blue-900 text-white relative overflow-hidden">
      <!-- Background Pattern -->
      <div class="absolute inset-0 opacity-5">
        <svg class="w-full h-full" viewBox="0 0 100 100" preserveAspectRatio="none">
          <defs>
            <pattern id="benefits-pattern" patternUnits="userSpaceOnUse" width="20" height="20">
              <circle cx="10" cy="10" r="8" fill="none" stroke="currentColor" stroke-width="1"/>
              <path d="M10,2 L12,5 L8,5 Z M18,10 L15,12 L15,8 Z M10,18 L8,15 L12,15 Z M2,10 L5,8 L5,12 Z" fill="currentColor"/>
            </pattern>
          </defs>
          <rect width="100%" height="100%" fill="url(#benefits-pattern)"/>
        </svg>
      </div>
      
      <div class="container mx-auto px-4 relative z-10">
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl font-bold mb-6">
            Transform Your Operations
          </h2>
          <p class="text-xl text-blue-100 max-w-3xl mx-auto">
            Join industry leaders who have revolutionized their maintenance operations with Preventence, 
            achieving measurable improvements in efficiency, reliability, and cost savings.
          </p>
        </div>
        
        <!-- ROI Metrics -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 mb-20">
          <div class="text-center group">
            <div class="bg-white/10 backdrop-blur-sm rounded-2xl p-8 hover:bg-white/20 transition-all duration-300 group-hover:scale-105">
              <div class="text-4xl md:text-5xl font-bold text-white mb-2">50%</div>
              <div class="text-blue-200 text-lg font-medium mb-2">Downtime Reduction</div>
              <div class="text-blue-100 text-sm">Average reduction in unplanned equipment downtime</div>
            </div>
          </div>
          
          <div class="text-center group">
            <div class="bg-white/10 backdrop-blur-sm rounded-2xl p-8 hover:bg-white/20 transition-all duration-300 group-hover:scale-105">
              <div class="text-4xl md:text-5xl font-bold text-white mb-2">30%</div>
              <div class="text-blue-200 text-lg font-medium mb-2">Cost Savings</div>
              <div class="text-blue-100 text-sm">Reduction in overall maintenance costs</div>
            </div>
          </div>
          
          <div class="text-center group">
            <div class="bg-white/10 backdrop-blur-sm rounded-2xl p-8 hover:bg-white/20 transition-all duration-300 group-hover:scale-105">
              <div class="text-4xl md:text-5xl font-bold text-white mb-2">15%</div>
              <div class="text-blue-200 text-lg font-medium mb-2">OEE Improvement</div>
              <div class="text-blue-100 text-sm">Increase in Overall Equipment Effectiveness</div>
            </div>
          </div>
          
          <div class="text-center group">
            <div class="bg-white/10 backdrop-blur-sm rounded-2xl p-8 hover:bg-white/20 transition-all duration-300 group-hover:scale-105">
              <div class="text-4xl md:text-5xl font-bold text-white mb-2">90%</div>
              <div class="text-blue-200 text-lg font-medium mb-2">Task Completion</div>
              <div class="text-blue-100 text-sm">On-time maintenance task completion rate</div>
            </div>
          </div>
        </div>
        
        <!-- Key Benefits Grid -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
          <!-- Left Column -->
          <div class="space-y-8">
            <div class="flex items-start space-x-6 group">
              <div class="flex-shrink-0 w-16 h-16 bg-white/20 rounded-2xl flex items-center justify-center group-hover:bg-white/30 transition-colors duration-300">
                <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path>
                </svg>
              </div>
              <div>
                <h3 class="text-2xl font-bold text-white mb-3">Minimize Unplanned Downtime</h3>
                <p class="text-blue-100 leading-relaxed">
                  Proactive maintenance scheduling and predictive analytics help prevent equipment failures 
                  before they occur, ensuring continuous operations and maximum productivity.
                </p>
              </div>
            </div>
            
            <div class="flex items-start space-x-6 group">
              <div class="flex-shrink-0 w-16 h-16 bg-white/20 rounded-2xl flex items-center justify-center group-hover:bg-white/30 transition-colors duration-300">
                <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                </svg>
              </div>
              <div>
                <h3 class="text-2xl font-bold text-white mb-3">Automate Workflows</h3>
                <p class="text-blue-100 leading-relaxed">
                  Intelligent automation reduces manual overhead, ensures consistency, and eliminates 
                  human error in maintenance scheduling and task assignment processes.
                </p>
              </div>
            </div>
            
            <div class="flex items-start space-x-6 group">
              <div class="flex-shrink-0 w-16 h-16 bg-white/20 rounded-2xl flex items-center justify-center group-hover:bg-white/30 transition-colors duration-300">
                <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path>
                </svg>
              </div>
              <div>
                <h3 class="text-2xl font-bold text-white mb-3">Extend Asset Life</h3>
                <p class="text-blue-100 leading-relaxed">
                  Strategic maintenance planning and comprehensive tracking help maximize equipment 
                  lifespan, reducing capital expenditure and improving return on investment.
                </p>
              </div>
            </div>
          </div>
          
          <!-- Right Column -->
          <div class="space-y-8">
            <div class="flex items-start space-x-6 group">
              <div class="flex-shrink-0 w-16 h-16 bg-white/20 rounded-2xl flex items-center justify-center group-hover:bg-white/30 transition-colors duration-300">
                <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 17h5l-5 5v-5zM9 7H4l5-5v5zM21 12l-8-4-8 4 8 4 8-4z"></path>
                </svg>
              </div>
              <div>
                <h3 class="text-2xl font-bold text-white mb-3">Real-Time Tracking</h3>
                <p class="text-blue-100 leading-relaxed">
                  Live dashboards and instant notifications provide complete visibility into maintenance 
                  activities, enabling quick decision-making and responsive management.
                </p>
              </div>
            </div>
            
            <div class="flex items-start space-x-6 group">
              <div class="flex-shrink-0 w-16 h-16 bg-white/20 rounded-2xl flex items-center justify-center group-hover:bg-white/30 transition-colors duration-300">
                <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path>
                </svg>
              </div>
              <div>
                <h3 class="text-2xl font-bold text-white mb-3">Data-Rich Analytics</h3>
                <p class="text-blue-100 leading-relaxed">
                  Comprehensive reporting and performance metrics provide actionable insights for 
                  continuous improvement and strategic maintenance planning decisions.
                </p>
              </div>
            </div>
            
            <div class="flex items-start space-x-6 group">
              <div class="flex-shrink-0 w-16 h-16 bg-white/20 rounded-2xl flex items-center justify-center group-hover:bg-white/30 transition-colors duration-300">
                <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"></path>
                </svg>
              </div>
              <div>
                <h3 class="text-2xl font-bold text-white mb-3">Ensure Compliance</h3>
                <p class="text-blue-100 leading-relaxed">
                  Digital SOPs and automated compliance tracking ensure adherence to safety standards 
                  and regulatory requirements, reducing risk and maintaining audit readiness.
                </p>
              </div>
            </div>
          </div>
        </div>
        
        <!-- ROI Calculator Section -->
        <div class="bg-white/10 backdrop-blur-sm rounded-3xl p-12 mt-20 text-center">
          <h3 class="text-3xl font-bold text-white mb-6">
            Calculate Your Potential ROI
          </h3>
          <p class="text-blue-100 text-lg mb-8 max-w-2xl mx-auto">
            See how much you could save with Preventence. Our ROI calculator shows potential cost savings 
            based on your operational parameters and industry benchmarks.
          </p>
          <button class="bg-white text-blue-800 px-8 py-4 rounded-lg font-semibold text-lg hover:bg-blue-50 transition-all duration-300 shadow-lg hover:shadow-xl">
            Calculate ROI
          </button>
        </div>
      </div>
    </section>

    <!-- CTA Section -->
    <section class="py-20 bg-white">
      <div class="container mx-auto px-4">
        <div class="bg-gradient-to-r from-blue-700 to-blue-900 rounded-3xl p-12 text-center text-white relative overflow-hidden">
          <!-- Background Pattern -->
          <div class="absolute inset-0 opacity-10">
            <svg class="w-full h-full" viewBox="0 0 100 100" preserveAspectRatio="none">
              <defs>
                <pattern id="cta-pattern" patternUnits="userSpaceOnUse" width="15" height="15">
                  <circle cx="7.5" cy="7.5" r="6" fill="none" stroke="currentColor" stroke-width="0.5"/>
                  <path d="M7.5,1.5 L9,4 L6,4 Z M13.5,7.5 L11,9 L11,6 Z M7.5,13.5 L6,11 L9,11 Z M1.5,7.5 L4,6 L4,9 Z" fill="currentColor"/>
                </pattern>
              </defs>
              <rect width="100%" height="100%" fill="url(#cta-pattern)"/>
            </svg>
          </div>
          
          <div class="relative z-10">
            <h2 class="text-4xl md:text-5xl font-bold mb-6">
              Ready to Transform Your Maintenance Operations?
            </h2>
            <p class="text-xl text-blue-100 mb-10 max-w-3xl mx-auto">
              Join thousands of industrial teams who trust Preventence to minimize downtime, 
              reduce costs, and achieve operational excellence. Start your free trial today.
            </p>
            
            <!-- CTA Buttons -->
            <div class="flex flex-col sm:flex-row gap-4 justify-center mb-12">
              <button class="bg-white text-blue-800 px-8 py-4 rounded-lg font-semibold text-lg hover:bg-blue-50 transition-all duration-300 shadow-lg hover:shadow-xl">
                Start Free Trial
              </button>
              <button class="border-2 border-white text-white px-8 py-4 rounded-lg font-semibold text-lg hover:bg-white hover:text-blue-800 transition-all duration-300">
                Schedule Demo
              </button>
            </div>
            
            <!-- Trust Indicators -->
            <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
              <div>
                <div class="text-2xl font-bold mb-2">14-Day</div>
                <div class="text-blue-200 text-sm">Free Trial</div>
              </div>
              <div>
                <div class="text-2xl font-bold mb-2">No Setup</div>
                <div class="text-blue-200 text-sm">Fees</div>
              </div>
              <div>
                <div class="text-2xl font-bold mb-2">24/7</div>
                <div class="text-blue-200 text-sm">Support</div>
              </div>
              <div>
                <div class="text-2xl font-bold mb-2">30-Day</div>
                <div class="text-blue-200 text-sm">Money Back</div>
              </div>
            </div>
          </div>
        </div>
        
        <!-- Contact Information -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mt-16">
          <div class="text-center p-8 rounded-2xl bg-gray-50 hover:shadow-lg transition-shadow duration-300">
            <div class="w-16 h-16 bg-blue-600 rounded-2xl flex items-center justify-center mx-auto mb-4">
              <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path>
              </svg>
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-2">Sales Consultation</h3>
            <p class="text-gray-600 mb-4">Speak with our maintenance experts to discuss your specific requirements and get a personalized solution.</p>
            <button class="text-blue-600 font-semibold hover:text-blue-800 transition-colors">
              Call Sales: +1 (555) 123-4567
            </button>
          </div>
          
          <div class="text-center p-8 rounded-2xl bg-gray-50 hover:shadow-lg transition-shadow duration-300">
            <div class="w-16 h-16 bg-blue-600 rounded-2xl flex items-center justify-center mx-auto mb-4">
              <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"></path>
              </svg>
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-2">Live Chat Support</h3>
            <p class="text-gray-600 mb-4">Get instant answers to your questions from our technical support team available 24/7.</p>
            <button class="text-blue-600 font-semibold hover:text-blue-800 transition-colors">
              Start Chat
            </button>
          </div>
          
          <div class="text-center p-8 rounded-2xl bg-gray-50 hover:shadow-lg transition-shadow duration-300">
            <div class="w-16 h-16 bg-blue-600 rounded-2xl flex items-center justify-center mx-auto mb-4">
              <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"></path>
              </svg>
            </div>
            <h3 class="text-xl font-bold text-gray-900 mb-2">Documentation</h3>
            <p class="text-gray-600 mb-4">Access comprehensive guides, API documentation, and best practices for implementing Preventence.</p>
            <button class="text-blue-600 font-semibold hover:text-blue-800 transition-colors">
              View Documentation
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-blue-900 text-white py-16">
      <div class="container mx-auto px-4">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 mb-12">
          <!-- Company Info -->
          <div class="lg:col-span-1">
            <div class="flex items-center space-x-2 mb-6">
              <div class="w-10 h-10 bg-white rounded-lg flex items-center justify-center">
                <span class="text-blue-900 font-bold text-lg">P</span>
              </div>
              <span class="text-xl font-bold">Preventence</span>
            </div>
            <p class="text-blue-200 mb-6 leading-relaxed">
              The intelligent preventive maintenance platform that helps industrial teams minimize downtime, 
              reduce costs, and achieve operational excellence through automated workflows and real-time analytics.
            </p>
            <div class="flex space-x-4">
              <a href="#" class="w-10 h-10 bg-white/10 rounded-full flex items-center justify-center hover:bg-white/20 transition-colors">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M24 4.557c-.883.392-1.832.656-2.828.775 1.017-.609 1.798-1.574 2.165-2.724-.951.564-2.005.974-3.127 1.195-.897-.957-2.178-1.555-3.594-1.555-3.179 0-5.515 2.966-4.797 6.045-4.091-.205-7.719-2.165-10.148-5.144-1.29 2.213-.669 5.108 1.523 6.574-.806-.026-1.566-.247-2.229-.616-.054 2.281 1.581 4.415 3.949 4.89-.693.188-1.452.232-2.224.084.626 1.956 2.444 3.379 4.6 3.419-2.07 1.623-4.678 2.348-7.29 2.04 2.179 1.397 4.768 2.212 7.548 2.212 9.142 0 14.307-7.721 13.995-14.646.962-.695 1.797-1.562 2.457-2.549z"/>
                </svg>
              </a>
              <a href="#" class="w-10 h-10 bg-white/10 rounded-full flex items-center justify-center hover:bg-white/20 transition-colors">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
                </svg>
              </a>
              <a href="#" class="w-10 h-10 bg-white/10 rounded-full flex items-center justify-center hover:bg-white/20 transition-colors">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M12.017 0C5.396 0 .029 5.367.029 11.987c0 5.079 3.158 9.417 7.618 11.174-.105-.949-.199-2.403.041-3.439.219-.937 1.406-5.957 1.406-5.957s-.359-.72-.359-1.781c0-1.663.967-2.911 2.168-2.911 1.024 0 1.518.769 1.518 1.688 0 1.029-.653 2.567-.992 3.992-.285 1.193.6 2.165 1.775 2.165 2.128 0 3.768-2.245 3.768-5.487 0-2.861-2.063-4.869-5.008-4.869-3.41 0-5.409 2.562-5.409 5.199 0 1.033.394 2.143.889 2.741.099.12.112.225.083.345-.09.375-.293 1.199-.333 1.363-.053.225-.172.271-.402.161-1.499-.69-2.436-2.878-2.436-4.626 0-3.767 2.735-7.229 7.881-7.229 4.141 0 7.355 2.95 7.355 6.899 0 4.111-2.595 7.431-6.201 7.431-1.21 0-2.348-.629-2.738-1.378 0 0-.599 2.282-.744 2.840-.282 1.084-1.039 2.441-1.548 3.272 1.189.365 2.434.572 3.741.572C18.598 24.001 23.965 18.634 23.965 12.014 23.965 5.395 18.598.029 12.017.029z"/>
                </svg>
              </a>
            </div>
          </div>
          
          <!-- Products -->
          <div>
            <h3 class="text-xl font-bold mb-6">Platform</h3>
            <ul class="space-y-3 text-blue-200">
              <li><a href="#features" class="hover:text-white transition-colors">Features</a></li>
              <li><a href="#capabilities" class="hover:text-white transition-colors">Capabilities</a></li>
              <li><a href="#" class="hover:text-white transition-colors">Integrations</a></li>
              <li><a href="#" class="hover:text-white transition-colors">API Documentation</a></li>
              <li><a href="#" class="hover:text-white transition-colors">Mobile Apps</a></li>
              <li><a href="#" class="hover:text-white transition-colors">Security</a></li>
            </ul>
          </div>
          
          <!-- Solutions -->
          <div>
            <h3 class="text-xl font-bold mb-6">Solutions</h3>
            <ul class="space-y-3 text-blue-200">
              <li><a href="#" class="hover:text-white transition-colors">Manufacturing</a></li>
              <li><a href="#" class="hover:text-white transition-colors">Warehousing</a></li>
              <li><a href="#" class="hover:text-white transition-colors">Service Providers</a></li>
              <li><a href="#" class="hover:text-white transition-colors">Enterprise</a></li>
              <li><a href="#" class="hover:text-white transition-colors">Small Business</a></li>
            </ul>
          </div>
          
          <!-- Company -->
          <div>
            <h3 class="text-xl font-bold mb-6">Company</h3>
            <ul class="space-y-3 text-blue-200">
              <li><a href="#" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#" class="hover:text-white transition-colors">Careers</a></li>
              <li><a href="#" class="hover:text-white transition-colors">News</a></li>
              <li><a href="#" class="hover:text-white transition-colors">Blog</a></li>
              <li><a href="#" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
            
            <h4 class="text-lg font-semibold mb-4 mt-8">Support</h4>
            <ul class="space-y-3 text-blue-200">
              <li><a href="#" class="hover:text-white transition-colors">Help Center</a></li>
              <li><a href="#" class="hover:text-white transition-colors">Documentation</a></li>
              <li><a href="#" class="hover:text-white transition-colors">Status Page</a></li>
            </ul>
          </div>
        </div>
        
        <!-- Newsletter -->
        <div class="border-t border-white/20 pt-12 mb-12">
          <div class="max-w-md mx-auto text-center lg:text-left lg:mx-0">
            <h3 class="text-2xl font-bold mb-4">Stay Updated</h3>
            <p class="text-blue-200 mb-6">Get the latest maintenance insights, product updates, and industry best practices delivered to your inbox.</p>
            <div class="flex flex-col sm:flex-row gap-3">
              <input 
                type="email" 
                placeholder="Enter your email" 
                class="flex-1 px-4 py-3 rounded-lg bg-white/10 border border-white/20 text-white placeholder-blue-200 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              />
              <button class="bg-blue-600 hover:bg-blue-500 text-white px-6 py-3 rounded-lg font-semibold transition-colors whitespace-nowrap">
                Subscribe
              </button>
            </div>
          </div>
        </div>
        
        <!-- Bottom Bar -->
        <div class="border-t border-white/20 pt-8">
          <div class="flex flex-col md:flex-row justify-between items-center">
            <div class="text-blue-200 mb-4 md:mb-0">
              <p>&copy; 2025 Preventence. All rights reserved.</p>
            </div>
            <div class="flex flex-wrap gap-6 text-blue-200">
              <a href="#" class="hover:text-white transition-colors">Privacy Policy</a>
              <a href="#" class="hover:text-white transition-colors">Terms of Service</a>
              <a href="#" class="hover:text-white transition-colors">Cookie Policy</a>
              <a href="#" class="hover:text-white transition-colors">GDPR</a>
            </div>
          </div>
        </div>
      </div>
    </footer>
    
    <NuxtRouteAnnouncer />
  </div>
</template>

<script setup>
import { ref } from 'vue'

const mobileMenuOpen = ref(false)

const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}
</script>

<style scoped>
@keyframes hero-float {
  0%, 100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-10px);
  }
}

.hero-float {
  animation: hero-float 3s ease-in-out infinite;
}
</style>

