<template>
  <div class="min-h-screen bg-gradient-to-br from-slate-900 via-slate-900/95 to-slate-900 text-white overflow-hidden relative">


<div class="fixed inset-0 pointer-events-none z-0">

  <div class="absolute top-1/4 left-1/4 w-[600px] h-[600px] 
              bg-gradient-to-r from-purple-500/10 to-cyan-500/10 
              rounded-full blur-3xl animate-pulse-slow"></div>

  <div class="absolute bottom-1/3 right-1/3 w-[500px] h-[500px] 
              bg-gradient-to-r from-blue-500/5 to-emerald-500/5 
              rounded-full blur-3xl animate-pulse-slow-delayed"></div>

  <!-- Subtle grid overlay -->
  <div class="absolute inset-0 opacity-5"
       style="background-image: 
       linear-gradient(to right, #ffffff 1px, transparent 1px), 
       linear-gradient(to bottom, #ffffff 1px, transparent 1px); 
       background-size: 50px 50px;">
  </div>

  <!-- Floating particles -->
  <div
    v-for="i in 20"
    :key="i"
    :style="{
      left: Math.random() * 100 + '%',
      top: Math.random() * 100 + '%',
      animationDelay: Math.random() * 5 + 's'
    }"
    class="absolute w-[1px] h-[1px] bg-white/30 rounded-full animate-float"
  ></div>

</div>

    <!-- Navigation -->
<nav class="flex justify-between items-center px-6 lg:px-16 py-6 relative z-20">

  <!-- Logo -->
  <div class="text-2xl font-bold tracking-tight">
    <span class="text-cyan-400">Linked</span><span class="text-white">Influence</span>
  </div>

  <!-- Desktop Menu -->
  <div class="hidden md:flex gap-10 items-center">
    <a href="#hero" class="nav-link">Accueil</a>
    <a href="#programme" class="nav-link">Programme</a>
    <a href="#resultats" class="nav-link">Résultats</a>
    <a href="#temoignages" class="nav-link">Témoignages</a>
    <a href="#contact" class="nav-link">Contact</a>

    <button 
      @click="scrollToSection('contact')" 
      class="px-6 py-3 border border-cyan-700/50 rounded-xl hover:border-cyan-400 hover:bg-cyan-500/10 transition-all duration-300 group relative overflow-hidden">
      <span class="relative z-10">Réserver un appel</span>
      <div class="absolute inset-0 bg-gradient-to-r from-cyan-500/0 via-cyan-500/10 to-cyan-500/0 translate-x-[-100%] group-hover:translate-x-[100%] transition-transform duration-500"></div>
    </button>
  </div>

  <!-- Hamburger Button (Mobile) -->
  <button 
    @click="isOpen = !isOpen"
    class="md:hidden flex flex-col gap-1.5 z-30">

    <span class="w-7 h-0.5 bg-white"></span>
    <span class="w-7 h-0.5 bg-white"></span>
    <span class="w-7 h-0.5 bg-white"></span>
  </button>

  <!-- Mobile Menu -->
  <div 
    v-show="isOpen"
    class="absolute top-full left-0 w-full bg-slate-900/95 backdrop-blur-xl border-t border-cyan-500/20 flex flex-col items-center gap-6 py-10 md:hidden">

    <a @click="isOpen = false" href="#hero" class="mobile-link">Accueil</a>
    <a @click="isOpen = false" href="#programme" class="mobile-link">Programme</a>
    <a @click="isOpen = false" href="#resultats" class="mobile-link">Résultats</a>
    <a @click="isOpen = false" href="#temoignages" class="mobile-link">Témoignages</a>
    <a @click="isOpen = false" href="#contact" class="mobile-link">Contact</a>

    <button 
      @click="scrollToSection('contact'); isOpen = false"
      class="mt-4 px-8 py-4 bg-gradient-to-r from-cyan-600 to-blue-600 rounded-2xl font-bold text-lg hover:shadow-[0_20px_40px_rgba(34,211,238,0.5)] transition-all duration-300">
      Réserver un appel
    </button>
  </div>

</nav>


    <!-- Hero Section -->
    <section id="hero" class="relative px-8 py-10 lg:py-10 max-w-7xl mx-auto text-center  ">
      <div class="relative z-10">
        <!-- Badge -->
   

        <!-- Main Headline -->
       <h1 class="text-3xl sm:text-4xl lg:text-8xl font-black leading-tight mb-8 text-center">
          <span class="text-transparent text-white ">Dominez LinkedIn</span>
          <br class="hidden lg:block" />
          <span class=""> comme un CEO</span>
        </h1>

        <!-- Subheadline -->
        <p class="text-xl lg:text-2xl text-gray-300 leading-relaxed mb-12 max-w-4xl mx-auto font-light">
          Programme d'accompagnement premium pour entrepreneurs et leaders qui veulent transformer leur LinkedIn 
          en <span class="text-cyan-300 font-semibold">machine à opportunités</span> et générer des clients qualifiés.
        </p>

        <!-- CTA Buttons -->
        <div class="flex flex-col sm:flex-row gap-6 justify-center mb-20 ">
          <button @click="scrollToSection('contact')" 
                  class="group relative px-10 py-5 bg-gradient-to-r from-cyan-600 bg-blue-600 rounded-2xl font-bold text-sm md:text-lg hover:from-cyan-500 hover:to-blue-500 hover:-translate-y-1  transition-all duration-300 overflow-hidden">
            <span class="relative z-10">Démarrer maintenant</span>
            <div class="absolute inset-0 bg-gradient-to-r from-cyan-400 to-blue-400 translate-x-[-100%] group-hover:translate-x-[100%] transition-transform duration-700"></div>
          </button>
          
          <button @click="scrollToSection('programme')" 
                  class="group relative px-10 py-5 bg-transparent border-2 border-cyan-700/50 rounded-2xl font-bold text-sm md:text-lg hover:border-cyan-400 hover:bg-cyan-500/10 transition-all duration-300 overflow-hidden">
            <span class="relative z-10 flex items-center justify-center gap-3 ">
              <svg class="w-6 h-6 " fill="none" stroke="currentColor" viewBox="0 0 24 24" >
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"/>
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
              </svg>
              Découvrir le programme
            </span>
          </button>
        </div>

        <!-- Trust Indicators -->
        <div class="relative z-10 flex flex-col lg:flex-row items-center justify-center gap-8 lg:gap-12 px-8 py-8 bg-slate-900 border border-slate-700/50 rounded-2xl backdrop-blur-md max-w-5xl mx-auto">
          <div class="flex flex-col items-center">
            <div class="text-cyan-300 text-2xl font-bold mb-1">97%</div>
            <div class="text-sm text-gray-400">Taux de satisfaction</div>
          </div>
          
          <div class="hidden lg:block w-px h-12 bg-gradient-to-b from-transparent via-slate-600 to-transparent"></div>
          
          <div class="flex flex-col lg:flex-row items-center">
            <div class="flex -space-x-3">
              <div v-for="i in 5" :key="i" 
                   :style="`background-image: url('https://i.pravatar.cc/150?img=${i+30}')`"
                   class="w-12 h-12 rounded-full border-2 border-slate-800 bg-cover bg-center"></div>
            </div>
            <div class="ml-4">
              <div class="text-lg font-semibold">50+ clients accompagnés</div>
              <div class="text-sm text-gray-400">en 2024</div>
            </div>
          </div>
          
          <div class="hidden lg:block w-px h-12 bg-gradient-to-b from-transparent via-slate-600 to-transparent"></div>
          
          <div class="flex flex-col items-center">
            <div class="flex text-yellow-400 mb-1">
              <svg v-for="i in 5" :key="i" class="w-5 h-5 fill-current" viewBox="0 0 24 24">
                <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
              </svg>
            </div>
            <div class="text-sm text-gray-400">Note moyenne 4.9/5</div>
          </div>

        </div>
      </div>
    </section>

    <!-- Programme Section -->
    <section id="programme" class="relative py-6 px-8 overflow-hidden ">
      <!-- Background Shape -->
      <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-full max-w-6xl h-[800px] bg-gradient-to-r from-cyan-500/5 via-transparent to-blue-500/5 blur-3xl"></div>
      
      <div class="relative max-w-7xl mx-auto">
        <!-- Section Header -->
      <div> <p class="text-4xl mx-auto text-center mb-14 font-semibold">Programme de le formation </p></div>

        <!-- Programme Cards -->
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
          <!-- Module 1 -->
          <div class="group relative bg-slate-900 border border-slate-700/50 rounded-3xl p-8 hover:border-cyan-500/50 hover:scale-[1.02] transition-all duration-500 overflow-hidden cursor-pointer"
              >
            <div class="absolute top-0 right-0 w-40 h-40 bg-cyan-500/10 blur-3xl rounded-full -translate-y-1/2 translate-x-1/2"></div>
            <div class="relative">
              <div class="w-16 h-16  bg-blue-600 rounded-2xl flex items-center justify-center mb-6 group-hover:rotate-12 transition-transform duration-300">
                <span class="text-2xl font-bold">01</span>
              </div>
              <h3 class="text-2xl font-bold mb-4">Fondations solides</h3>
              <p class="text-gray-400 mb-6">Optimisation complète de votre profil pour convertir les visiteurs en opportunités.</p>
              <ul class="space-y-3">
                <li class="flex items-center gap-3 text-gray-300">
                  <svg class="w-5 h-5 text-cyan-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                  </svg>
                  Audit de profil détaillé
                </li>
                <li class="flex items-center gap-3 text-gray-300">
                  <svg class="w-5 h-5 text-cyan-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                  </svg>
                  Positionnement d'expert
                </li>
                <li class="flex items-center gap-3 text-gray-300">
                  <svg class="w-5 h-5 text-cyan-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                  </svg>
                  Copywriting stratégique
                </li>
              </ul>
            </div>
            <div class="absolute bottom-0 left-0 right-0 h-1 bg-gradient-to-r from-cyan-500 to-blue-500 transform scale-x-0 group-hover:scale-x-100 transition-transform duration-500 origin-left"></div>
          </div>

          <!-- Module 2 -->
          <div class="group relative bg-slate-900 border border-slate-700/50 rounded-3xl p-8 hover:border-cyan-500/50 hover:scale-[1.02] transition-all duration-500 overflow-hidden cursor-pointer"
               @mouseenter="showModuleDetails(2)">
            <div class="absolute top-0 right-0 w-40 h-40 bg-blue-500/10 blur-3xl rounded-full -translate-y-1/2 translate-x-1/2"></div>
            <div class="relative">
              <div class="w-16 h-16  bg-blue-600 rounded-2xl flex items-center justify-center mb-6  transition-transform duration-300">
                <span class="text-2xl font-bold">02</span>
              </div>
              <h3 class="text-2xl font-bold mb-4">Content stratégique</h3>
              <p class="text-gray-400 mb-6">Développez une présence qui attire naturellement votre audience idéale.</p>
              <ul class="space-y-3">
                <li class="flex items-center gap-3 text-gray-300">
                  <svg class="w-5 h-5 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                  </svg>
                  Calendrier éditorial avancé
                </li>
                <li class="flex items-center gap-3 text-gray-300">
                  <svg class="w-5 h-5 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                  </svg>
                  Formats gagnants
                </li>
                <li class="flex items-center gap-3 text-gray-300">
                  <svg class="w-5 h-5 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                  </svg>
                  Storytelling d'impact
                </li>
              </ul>
            </div>
            <div class="absolute bottom-0 left-0 right-0 h-1 bg-gradient-to-r from-blue-500 to-purple-500 transform scale-x-0 group-hover:scale-x-100 transition-transform duration-500 origin-left"></div>
          </div>

          <!-- Module 3 -->
          <div class="group relative bg-slate-900 border border-slate-700/50 rounded-3xl p-8 hover:border-cyan-500/50 hover:scale-[1.02] transition-all duration-500 overflow-hidden cursor-pointer"
               @mouseenter="showModuleDetails(3)">
            <div class="absolute top-0 right-0 w-40 h-40 bg-purple-500/10 blur-3xl rounded-full -translate-y-1/2 translate-x-1/2"></div>
            <div class="relative">
              <div class="w-16 h-16 bg-blue-600 rounded-2xl flex items-center justify-center mb-6 group-hover:rotate-12 transition-transform duration-300">
                <span class="text-2xl font-bold">03</span>
              </div>
              <h3 class="text-2xl font-bold mb-4">Génération clients</h3>
              <p class="text-gray-400 mb-6">Transformez votre réseau en pipeline de prospects qualifiés.</p>
              <ul class="space-y-3">
                <li class="flex items-center gap-3 text-gray-300">
                  <svg class="w-5 h-5 text-purple-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                  </svg>
                  Stratégie networking
                </li>
                <li class="flex items-center gap-3 text-gray-300">
                  <svg class="w-5 h-5 text-purple-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                  </svg>
                  Messaging qui convertit
                </li>
                <li class="flex items-center gap-3 text-gray-300">
                  <svg class="w-5 h-5 text-purple-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                  </svg>
                  Automatisation intelligente
                </li>
              </ul>
            </div>
            <div class="absolute bottom-0 left-0 right-0 h-1 bg-gradient-to-r from-purple-500 to-pink-500 transform scale-x-0 group-hover:scale-x-100 transition-transform duration-500 origin-left"></div>
          </div>
        </div>

        <!-- Module Details -->
     
      </div>
    </section>

    <!-- Résultats Section -->
    <section id="resultats" class="relative py-6 px-8 ">
      <div class="max-w-7xl mx-auto">
        <!-- Section Header -->
        <div class="text-center mb-20">
    
          <p class="text-4xl mx-auto text-center mb-14 mt-10 font-semibold">
            Ce que nos élèves accomplissent en 90 jours
          </p>
        </div>

        <!-- Stats Cards -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 mb-20">
          <!-- Stat 1 -->
          <div class="group relative bg-slate-900 border-slate-700/50 rounded-3xl p-8 hover:border-blue-500  transition-all duration-500">
            <div class="text-5xl font-bold text-cyan-400 mb-4">+300%</div>
            <div class="text-xl font-semibold mb-3">Visibilité augmentée</div>
            <div class="text-gray-400">Augmentation moyenne des vues de profil</div>
          </div>

          <!-- Stat 2 -->
          <div class="group relative bg-slate-900 border border-slate-700/50 rounded-3xl p-8 hover:border-blue-500 transition-all duration-500">
            <div class="text-5xl font-bold text-cyan-400 mb-4">+15</div>
            <div class="text-xl font-semibold mb-3">Opportunités mensuelles</div>
            <div class="text-gray-400">Nouvelles opportunités business par mois</div>
          </div>

          <!-- Stat 3 -->
          <div class="group relative bg-slate-900 border border-slate-700/50 rounded-3xl p-8 hover:border-blue-500  transition-all duration-500">
            <div class="text-5xl font-bold text-blue-400 mb-4">4.9/5</div>
            <div class="text-xl font-semibold mb-3">Satisfaction client</div>
            <div class="text-gray-400">Note moyenne sur l'accompagnement</div>
          </div>

          <!-- Stat 4 -->
          <div class="group relative bg-slate-900 border border-slate-700/50 rounded-3xl p-8 hover:border-blue-500  transition-all duration-500">
            <div class="text-5xl font-bold text-purple-400 mb-4">12 sem.</div>
            <div class="text-xl font-semibold mb-3">Transformation complète</div>
            <div class="text-gray-400">De l'anonymat à l'expert reconnu</div>
          </div>
        </div>

        <!-- Client Results -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
          <!-- Before/After -->
          <div class="relative">
            <div class="text-3xl font-bold mb-8">Avant / Après</div>
            <div class="space-y-6">
              <div class="flex items-start gap-4 group cursor-pointer"
                   v-for="(result, index) in beforeAfterResults" 
                   :key="index"
                   @mouseenter="activeResult = index">
                <div :class="`w-12 h-12 rounded-xl flex items-center justify-center transition-all duration-300 ${result.iconBg}`">
                  <svg class="w-6 h-6" :class="result.iconColor" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" :d="result.iconPath"/>
                  </svg>
                </div>
                <div class="flex-1">
                  <div class="flex justify-between items-center mb-2">
                    <div class="font-semibold text-lg">{{ result.title }}</div>
                    <div class="text-cyan-400 font-bold">{{ result.after }}</div>
                  </div>
                  <div class="h-2 bg-slate-800 rounded-full overflow-hidden">
                    <div :class="`h-full rounded-full transition-all duration-700 ${result.gradient} transform ${activeResult === index ? 'scale-x-100' : 'scale-x-0'} origin-left`" 
                         :style="{width: result.percentage}"></div>
                  </div>
                  <div class="flex justify-between text-sm text-gray-400 mt-1">
                    <span>Avant: {{ result.before }}</span>
                    <span>Après: {{ result.after }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>

        
          <div class="relative">
            <div class="relative h-[400px]  rounded-3xl p-8 ">
            
            <img src="@/public/images/groupimg.jpg" class="rounded-3xl"/>
              
            </div>
          </div>

         
        </div>
      </div>
    </section>





    <!-- Témoignages Section -->
    <section id="temoignages" class="relative py-6 px-8 overflow-hidden">




<div>
    <p class="text-4xl mx-auto text-center mb-14 mt-10 font-semibold">
            Les témoignages de nos élèves.
          </p>
</div>




      <!-- Background Elements -->
      <div class="absolute top-0 left-0 w-full h-64 bg-gradient-to-b from-cyan-500/5 to-transparent"></div>
      
      <div class="relative max-w-7xl mx-auto ">
        <!-- Section Header -->
        <div class="text-center mb-20">
        
        </div>

        <!-- Testimonials Slider -->
        <div class="relative max-w-6xl mx-auto mb-16 ">
          <!-- Main Testimonial -->
          <div 
            :class="`relative bg-slate-900 rounded-3xl p-12 transition-all duration-700 overflow-hidden`"
            style="min-height: 400px;"
          >
            <!-- Quote Icon -->
            <div class="absolute top-8 right-8 opacity-10">
              <svg class="w-32 h-32 text-cyan-400" fill="currentColor" viewBox="0 0 24 24">
                <path d="M6 17h3l2-4V7H5v6h3zm8 0h3l2-4V7h-6v6h3z"/>
              </svg>
            </div>

            <!-- Stars -->
            <div class="flex gap-1 mb-8">
              <svg 
                v-for="i in 5" 
                :key="i" 
                class="w-7 h-7 text-yellow-400 fill-yellow-400" 
                viewBox="0 0 24 24"
              >
                <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
              </svg>
            </div>

            <!-- Text -->
            <p class="text-sm lg:text-3xl text-white leading-relaxed mb-12 font-light">
              "{{ testimonials[activeTestimonial].text }}"
            </p>

            <!-- Author -->
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-6">
                <div class="relative">
                  <div class="absolute inset-0 bg-gradient-to-br from-cyan-500 to-blue-500 rounded-full blur-lg opacity-50"></div>
                  <img 
                    :src="testimonials[activeTestimonial].image" 
                    :alt="testimonials[activeTestimonial].name"
                    class="relative w-20       h-20 rounded-full border-2 border-cyan-400/50"
                  />
                </div>
                <div>
                  <h4 class=" text-sm lg:text-2xl font-bold">{{ testimonials[activeTestimonial].name }}</h4>
                  <p class="text-cyan-300">{{ testimonials[activeTestimonial].role }}</p>
                  <p class="text-gray-400">{{ testimonials[activeTestimonial].company }}</p>
                </div>
              </div>
              
              <!-- Results -->
              <div class="hidden lg:block text-right">
                <div class="text-4xl font-bold text-cyan-400 mb-2">+{{ testimonials[activeTestimonial].results }}</div>
                <div class="text-gray-400">opportunités en 3 mois</div>
              </div>
            </div>

            <!-- Navigation Dots -->
            <div class="absolute bottom-8 left-1/2 -translate-x-1/2 flex gap-3">
              <button
                v-for="(_, index) in testimonials"
                :key="index"
                @click="goToTestimonial(index)"
                class="relative w-16 h-2 bg-gray-800 rounded-full overflow-hidden group"
              >
                <div 
                  :class="`absolute inset-0 bg-gradient-to-r from-cyan-500 to-blue-500 rounded-full transition-transform duration-500 origin-left ${
                    index === activeTestimonial ? 'scale-x-100' : 'scale-x-0'
                  }`"
                ></div>
              </button>
            </div>
          </div>

          <!-- Navigation Buttons -->
          <button 
            @click="prevTestimonial"
            class="absolute left-0 top-1/2 -translate-y-1/2 -translate-x-12 w-14 h-14 bg-slate-900/80 backdrop-blur-sm border border-cyan-500/30 rounded-full flex items-center justify-center hover:bg-cyan-600 hover:border-cyan-400 transition-all duration-300 group"
          >
            <svg class="w-6 h-6 text-gray-400 group-hover:text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/>
            </svg>
          </button>
          
          <button 
            @click="nextTestimonial"
            class="absolute right-0 top-1/2 -translate-y-1/2 translate-x-12 w-14 h-14 bg-slate-900/80 backdrop-blur-sm border border-cyan-500/30 rounded-full flex items-center justify-center hover:bg-cyan-600 hover:border-cyan-400 transition-all duration-300 group"
          >
            <svg class="w-6 h-6 text-gray-400 group-hover:text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
            </svg>
          </button>
        </div>

        <!-- All Testimonials Grid -->
        <!-- <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div v-for="(testimonial, index) in testimonials" 
               :key="testimonial.id"
               @click="goToTestimonial(index)"
               :class="`group relative bg-gradient-to-br from-slate-800/30 to-slate-900/20 border ${index === activeTestimonial ? 'border-cyan-500/50' : 'border-slate-700/50'} rounded-2xl p-6 cursor-pointer transition-all duration-300 hover:border-cyan-500/50 hover:scale-[1.02]`">
            <div class="flex items-center gap-4 mb-4">
              <img :src="testimonial.image" :alt="testimonial.name" class="w-12 h-12 rounded-full border-2 border-cyan-500/30">
              <div>
                <div class="font-bold">{{ testimonial.name }}</div>
                <div class="text-sm text-cyan-300">{{ testimonial.role }}</div>
              </div>
            </div>
            <p class="text-gray-300 text-sm line-clamp-3">"{{ testimonial.textShort }}"</p>
            <div class="flex gap-1 mt-4">
              <svg v-for="i in 5" :key="i" class="w-4 h-4 text-yellow-400 fill-yellow-400" viewBox="0 0 24 24">
                <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
              </svg>
            </div>
          </div>
        </div> -->
      </div>
    </section>

    <!-- CTA Section -->
    <section id="contact" class="relative py-6 px-4 overflow-hidden">
      <!-- Background -->
      <!-- <div class="absolute inset-0 bg-gradient-to-br from-cyan-500/10 via-blue-500/5 to-purple-500/10"></div>
      <div class="absolute top-0 left-0 w-full h-32 bg-gradient-to-b from-slate-900 to-transparent"></div> -->
      
      <div class="relative max-w-4xl mx-auto text-center">
        <!-- Badge -->
        <!-- <div class="inline-flex items-center gap-3 px-8 py-4 bg-gradient-to-r from-cyan-500/10 to-blue-500/10 border border-cyan-500/30 rounded-full mb-8 backdrop-blur-sm">
          <div class="relative">
            <div class="absolute inset-0 bg-cyan-500/20 rounded-full animate-ping"></div>
            <div class="relative w-3 h-3 bg-cyan-400 rounded-full"></div>
          </div>
          <span class="text-lg text-cyan-300 font-semibold">Places limitées disponibles</span>
        </div> -->

        <!-- Headline -->
       

        <!-- Description -->
        <p class="text-2xl text-white mb-12 max-w-2xl mx-auto">
          Rejoignez le programme d'accompagnement LinkedIn le plus exclusif du marché. 
          Transformez votre profil en véritable aimant à opportunités.
        </p>

        <!-- CTA Card -->
       <div class="relative bg-slate-900 border border-cyan-500/30 rounded-3xl p-10 lg:p-14 mb-12 backdrop-blur-md">

  <!-- Header / Price -->
  <div class="text-center mb-10">
    <!-- <div class="inline-block px-6 py-3 rounded-full bg-cyan-500/10 border border-cyan-400/30 text-cyan-400 font-semibold mb-4">
      Offre Premium
    </div> -->
    <div class="text-6xl font-extrabold text-cyan-400 mb-2">5900€</div>
    <p class="text-gray-400">Investissement total – paiement unique</p>
  </div>

  <!-- Content -->
  <div class="grid grid-cols-1 lg:grid-cols-2 gap-10 items-start">

    <!-- Includes -->
    <div class="bg-slate-900/40 rounded-2xl p-2 border border-white/10 space-y-5">
      <h3 class="text-xl font-bold text-white mb-4">Ce que tu obtiens :</h3>

      <div v-for="(item, index) in includes" :key="index" class="flex items-start gap-4">
        <div class="hidden lg:flex flex-shrink-0 mt-1">
          <svg class="w-6 h-6 text-cyan-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
          </svg>
        </div>
        <span class="text-gray-200 leading-relaxed">{{ item }}</span>
      </div>
    </div>

    <!-- CTA -->
    <div class="flex flex-col justify-between h-full text-center lg:text-left">

      <div>
        <h3 class="text-2xl font-bold text-white mb-4">
          Prêt à passer au niveau supérieur ?
        </h3>
        <p class="text-gray-400 mb-8">
          Réserve ton appel stratégique gratuit et voyons ensemble comment transformer ton projet en machine à résultats.
        </p>
      </div>

      <div class="text-center lg:text-left">
        <button 
          @click="openCalendly"
          class="group relative w-full lg:w-auto px-14 py-6 bg-gradient-to-r from-cyan-600 to-blue-600 rounded-2xl font-bold text-sm lg:text-xl  transition-all duration-300 overflow-hidden">

          <span class="relative z-10">Réserver mon appel →</span>
          <div class="absolute inset-0 bg-gradient-to-r from-cyan-400 to-blue-400 translate-x-[-100%]  transition-transform duration-700"></div>
        </button>

        <div class="text-gray-400 text-sm mt-4">
          Appel découverte 100% gratuit  sans engagement
        </div>
      </div>

    </div>

  </div>
</div>


        <!-- Guarantee -->
        <!-- <div class="inline-flex items-center gap-4 px-6 py-4 bg-gradient-to-r from-emerald-500/10 to-cyan-500/10 border border-emerald-500/30 rounded-full backdrop-blur-sm">
          <svg class="w-6 h-6 text-emerald-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
          </svg>
          <span class="text-emerald-300">Garantie satisfait ou remboursé sous 14 jours</span>
        </div> -->
      </div>
    </section>

    <!-- Footer -->
 <footer class="relative bg-slate-900  border-t border-cyan-500/20 py-2 px-8 backdrop-blur-md">
  <div class="max-w-7xl mx-auto">

    <!-- Top Section -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-12 items-center mb-4">

      <!-- Brand -->
      <div class="text-center lg:text-left">
        <div class="text-3xl font-extrabold tracking-wide">
          <span class="text-cyan-400">Linked</span><span class="text-white">Influence</span>
        </div>
        <p class="text-gray-400 mt-3 max-w-sm">
          Transforme ton audience LinkedIn en clients premium grâce à une stratégie qui convertit.
        </p>
      </div>

      <!-- Links -->
      <div class="flex flex-col sm:flex-row justify-center gap-6 text-center">
        <a href="#" class="text-gray-400 hover:text-cyan-300 transition-colors">Mentions légales</a>
        <a href="#" class="text-gray-400 hover:text-cyan-300 transition-colors">CGV</a>
        <a href="#" class="text-gray-400 hover:text-cyan-300 transition-colors">Confidentialité</a>
      </div>

      <!-- Social -->
      <div class="flex justify-center lg:justify-end gap-6">

        <!-- Twitter -->
        <a href="#" class="group w-12 h-12 rounded-xl bg-slate-800/50 border border-cyan-500/20 flex items-center justify-center hover:bg-cyan-500/10 hover:border-cyan-400 transition-all duration-300">
          <svg class="w-5 h-5 text-gray-400 group-hover:text-cyan-300" fill="currentColor" viewBox="0 0 24 24">
            <path d="M8.29 20.251c7.547 0 11.675-6.253 11.675-11.675 0-.178 0-.355-.012-.53A8.348 8.348 0 0022 5.92a8.19 8.19 0 01-2.357.646 4.118 4.118 0 001.804-2.27 8.224 8.224 0 01-2.605.996 4.107 4.107 0 00-6.993 3.743 11.65 11.65 0 01-8.457-4.287 4.106 4.106 0 001.27 5.477A4.072 4.072 0 012.8 9.713v.052a4.105 4.105 0 003.292 4.022 4.095 4.095 0 01-1.853.07 4.108 4.108 0 003.834 2.85A8.233 8.233 0 012 18.407a11.616 11.616 0 006.29 1.84"/>
          </svg>
        </a>

        <!-- LinkedIn -->
        <a href="#" class="group w-12 h-12 rounded-xl bg-slate-800/50 border border-cyan-500/20 flex items-center justify-center hover:bg-cyan-500/10 hover:border-cyan-400 transition-all duration-300">
          <svg class="w-5 h-5 text-gray-400 group-hover:text-cyan-300" fill="currentColor" viewBox="0 0 24 24">
            <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
          </svg>
        </a>

      </div>
    </div>


  </div>
</footer>

  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'

gsap.registerPlugin(ScrollTrigger)

// Navigation
const scrollToSection = (sectionId) => {
  const element = document.getElementById(sectionId)
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' })
  }
}

// Programme Section
const activeModule = ref(null)
const modules = {
  1: {
    id: 1,
    title: "Fondations solides",
    description: "Nous reconstruisons votre profil LinkedIn de A à Z pour qu'il convertisse chaque visiteur en opportunité.",
    details: [
      { title: "Audit approfondi", text: "Analyse complète de votre profil actuel" },
      { title: "Positionnement expert", text: "Définition de votre niche et message unique" },
      { title: "Copywriting premium", text: "Rédaction de chaque section pour convaincre" },
      { title: "Visuel professionnel", text: "Photo de profil et bannière optimisées" }
    ]
  },
  2: {
    id: 2,
    title: "Content stratégique",
    description: "Apprenez à créer du contenu qui positionne comme expert et attire votre audience idéale.",
    details: [
      { title: "Calendrier éditorial", text: "Planification stratégique sur 3 mois" },
      { title: "Formats performants", text: "Posts, articles, vidéos, carrousels" },
      { title: "Storytelling d'impact", text: "Techniques narratives avancées" },
      { title: "Optimisation SEO", text: "Keywords et hashtags stratégiques" }
    ]
  },
  3: {
    id: 3,
    title: "Génération clients",
    description: "Transformez votre réseau en pipeline constant de prospects qualifiés prêts à travailler avec vous.",
    details: [
      { title: "Stratégie networking", text: "Approche ciblée et authentique" },
      { title: "Messaging efficace", text: "Scripts pour conversations convertissantes" },
      { title: "Automatisation intelligente", text: "Outils pour scaler sans spam" },
      { title: "Funnel LinkedIn", text: "Processus complet de génération de leads" }
    ]
  }
}

const showModuleDetails = (moduleId) => {
  activeModule.value = modules[moduleId]
}

// Résultats Section
const activeResult = ref(0)
const beforeAfterResults = [
  {
    title: "Visites profil",
    before: "50/mois",
    after: "1.5k/mois",
    percentage: "100%",
    gradient: "bg-gradient-to-r from-cyan-500 to-blue-500",
    iconBg: "bg-cyan-500/20",
    iconColor: "text-cyan-400",
    iconPath: "M15 12a3 3 0 11-6 0 3 3 0 016 0z M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"
  },
  {
    title: "Opportunités",
    before: "1-2/mois",
    after: "15+/mois",
    percentage: "100%",
    gradient: "bg-gradient-to-r from-blue-500 to-purple-500",
    iconBg: "bg-blue-500/20",
    iconColor: "text-blue-400",
    iconPath: "M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"
  },
  {
    title: "Engagement",
    before: "2%",
    after: "12%",
    percentage: "100%",
    gradient: "bg-gradient-to-r from-purple-500 to-pink-500",
    iconBg: "bg-purple-500/20",
    iconColor: "text-purple-400",
    iconPath: "M14 10h4.764a2 2 0 011.789 2.894l-3.5 7A2 2 0 0115.263 21h-4.017c-.163 0-.326-.02-.485-.06L7 20m7-10V5a2 2 0 00-2-2h-.095c-.5 0-.905.405-.905.905 0 .714-.211 1.412-.608 2.006L7 11v9m7-10h-2M7 20H5a2 2 0 01-2-2v-6a2 2 0 012-2h2.5"
  }
]

// Témoignages Section
const activeTestimonial = ref(0)
const testimonials = [
  {
    id: 1,
    name: "Marie Dubois",
    role: "CEO Tech Startup",
    company: "Innovatech",
    image: "https://i.pravatar.cc/150?img=33",
    text: "En 3 mois, mon LinkedIn est passé de quasi-invisible à une véritable machine à opportunités. J'ai signé 3 contrats majeurs grâce aux leads générés. L'investissement a été rentabilisé en 30 jours.",
    textShort: "Mon LinkedIn est passé de quasi-invisible à une véritable machine à opportunités...",
    results: "12",
    gradient: "from-cyan-600/20 to-blue-600/20"
  },
  {
    id: 2,
    name: "Thomas Leroy",
    role: "Consultant Senior",
    company: "Strategy Partners",
    image: "https://i.pravatar.cc/150?img=45",
    text: "Je pensais bien maîtriser LinkedIn, mais ce programme m'a ouvert les yeux. Ma visibilité a été multipliée par 5 et je reçois maintenant des demandes de la part des entreprises que je cible activement.",
    textShort: "Ma visibilité multipliée par 5 et des demandes des entreprises que je cible...",
    results: "8",
    gradient: "from-blue-600/20 to-purple-600/20"
  },
  {
    id: 3,
    name: "Sophie Martin",
    role: "Directrice Marketing",
    company: "Global Brand",
    image: "https://i.pravatar.cc/150?img=28",
    text: "La transformation a été radicale. Non seulement j'ai développé mon business, mais j'ai aussi renforcé ma crédibilité d'expert. Aujourd'hui, on me sollicite pour des conférences et des partenariats prestigieux.",
    textShort: "Transformation radicale, crédibilité d'expert renforcée, sollicitations pour conférences...",
    results: "15",
    gradient: "from-purple-600/20 to-pink-600/20"
  }
]

const isOpen = ref(false)
const nextTestimonial = () => {
  activeTestimonial.value = (activeTestimonial.value + 1) % testimonials.length
}

const prevTestimonial = () => {
  activeTestimonial.value = (activeTestimonial.value - 1 + testimonials.length) % testimonials.length
}

const goToTestimonial = (index) => {
  activeTestimonial.value = index
}

// CTA Section
const includes = [
  "semaines d'accompagnement",
  "6 sessions coaching 1:1",
  "Audit complet de votre profil",
  "Accès à la communauté privée",
  "Ressources exclusives",
  "Support illimité par email"
]

const openCalendly = () => {
  window.open('https://calendly.com', '_blank')
}

// GSAP Animations
onMounted(() => {
  // Animate sections on scroll
  gsap.utils.toArray('section').forEach((section, i) => {
    gsap.from(section, {
      scrollTrigger: {
        trigger: section,
        start: 'top 80%',
        end: 'bottom 20%',
        toggleActions: 'play none none reverse'
      },
      y: 50,
      opacity: 0,
      duration: 1,
      delay: i * 0.1
    })
  })

  // Animate cards
  gsap.utils.toArray('.group').forEach((card, i) => {
    gsap.from(card, {
      scrollTrigger: {
        trigger: card,
        start: 'top 85%',
        toggleActions: 'play none none reverse'
      },
      y: 30,
      opacity: 0,
      duration: 0.8,
      delay: i * 0.1
    })
  })

  // Animate numbers
  gsap.utils.toArray('.text-5xl.font-bold').forEach((num) => {
    gsap.from(num, {
      scrollTrigger: {
        trigger: num,
        start: 'top 90%',
        toggleActions: 'play none none reverse'
      },
      textContent: 0,
      duration: 2,
      ease: 'power2.out',
      snap: { textContent: 1 }
    })
  })

  // Floating cursor effect
  const cursor = document.createElement('div')
  cursor.className = 'fixed w-8 h-8 border-2 border-cyan-400/30 rounded-full pointer-events-none z-50 mix-blend-difference'
  document.body.appendChild(cursor)

  document.addEventListener('mousemove', (e) => {
    gsap.to(cursor, {
      x: e.clientX - 16,
      y: e.clientY - 16,
      duration: 0.3,
      ease: 'power2.out'
    })
  })

  // Remove cursor on unmount
  onUnmounted(() => {
    cursor.remove()
  })
})

onUnmounted(() => {
  ScrollTrigger.getAll().forEach(trigger => trigger.kill())
})
</script>

<style scoped>
@keyframes float {
  0%, 100% {
    transform: translateY(0) translateX(0);
  }
  25% {
    transform: translateY(-20px) translateX(10px);
  }
  50% {
    transform: translateY(-10px) translateX(-10px);
  }
  75% {
    transform: translateY(-15px) translateX(5px);
  }
}

@keyframes pulse-slow {
  0%, 100% {
    opacity: 0.6;
    transform: scale(1);
  }
  50% {
    opacity: 0.8;
    transform: scale(1.05);
  }
}

@keyframes pulse-slow-delayed {
  0%, 100% {
    opacity: 0.4;
    transform: scale(1);
  }
  50% {
    opacity: 0.6;
    transform: scale(1.1);
  }
}

.animate-float {
  animation: float 20s ease-in-out infinite;
}

.animate-pulse-slow {
  animation: pulse-slow 8s ease-in-out infinite;
}

.animate-pulse-slow-delayed {
  animation: pulse-slow-delayed 12s ease-in-out infinite;
  animation-delay: 2s;
}

/* Custom scrollbar */
::-webkit-scrollbar {
  width: 10px;
}

::-webkit-scrollbar-track {
  background: #0f172a;
}

::-webkit-scrollbar-thumb {
  background: linear-gradient(to bottom, #06b6d4, #3b82f6);
  border-radius: 5px;
}

::-webkit-scrollbar-thumb:hover {
  background: linear-gradient(to bottom, #0891b2, #2563eb);
}

/* Line clamp utility */
.line-clamp-3 {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

/* Selection color */
::selection {
  background: rgba(6, 182, 212, 0.3);
  color: white;
}

/* Glass effect */
.glass-effect {
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
}
</style>