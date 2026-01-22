<template>
  <div class="bg-gradient-to-br from-gray-900 via-purple-900 to-gray-900">
  <div class="min-h-screen text-white overflow-hidden ">

     <!-- NAVBAR -->
    <nav class="container mx-auto px-6 py-6 flex items-center justify-between relative">

      <!-- LOGO -->
      <div class="flex items-center space-x-2">
        <div class="w-8 h-8 bg-cyan-400 rounded-full"></div>
        <span class="text-xl font-bold">PayFlow</span>
      </div>

      <!-- MENU DESKTOP -->
      <ul class="hidden md:flex space-x-8 text-sm">
        <li><a href="#" class="hover:text-cyan-400 transition">Home</a></li>
        <li><a href="#" class="hover:text-cyan-400 transition">About Us</a></li>
        <li><a href="#" class="hover:text-cyan-400 transition">Features</a></li>
        <li><a href="#" class="hover:text-cyan-400 transition">Solutions</a></li>
      </ul>

      <!-- HAMBURGER MOBILE -->
      <button
        @click="menuOpen = !menuOpen"
        class="md:hidden flex flex-col space-y-1 z-50"
      >
        <span
          class="w-6 h-0.5 bg-white transition"
          :class="menuOpen && 'rotate-45 translate-y-1.5'"
        ></span>
        <span
          class="w-6 h-0.5 bg-white transition"
          :class="menuOpen && 'opacity-0'"
        ></span>
        <span
          class="w-6 h-0.5 bg-white transition"
          :class="menuOpen && '-rotate-45 -translate-y-1.5'"
        ></span>
      </button>

      <!-- MENU MOBILE -->
      <div
        v-show="menuOpen"
        class="fixed inset-0 bg-[#020617] flex flex-col items-center justify-center space-y-10 text-lg md:hidden z-40"
      >
        <a @click="closeMenu" href="#" class="hover:text-cyan-400">Home</a>
        <a @click="closeMenu" href="#" class="hover:text-cyan-400">About Us</a>
        <a @click="closeMenu" href="#" class="hover:text-cyan-400">Features</a>
        <a @click="closeMenu" href="#" class="hover:text-cyan-400">Solutions</a>
      </div>

    </nav>

    <main class="container mx-auto px-6 py-16 relative">
      <div class="grid md:grid-cols-2 gap-12 items-center">
        <div class="space-y-6">
          <div class="hero-reveal flex items-center space-x-2 text-sm text-gray-400">
            <div class="w-2 h-2 bg-cyan-400 rounded-full animate-pulse"></div>
            <span>100% SECURE PAYMENT METHOD</span>
          </div>
          
          <h1 class="hero-title text-5xl md:text-6xl font-bold leading-tight">
            <span class="block overflow-hidden">
              <span class="inline-block">The Next</span>
            </span>
            <span class="block overflow-hidden">
              <span class="inline-block text-cyan-400">Generation</span>
            </span>
            <span class="block overflow-hidden">
              <span class="inline-block">Payment Method.</span>
            </span>
          </h1>
          
          <p class="hero-reveal text-gray-400 text-lg max-w-md">
            Our secure payment method makes shopping effortlessly. We made contactless, easy & fast under security.
          </p>

          <div class="hero-reveal">
            <button class="bg-cyan-400 text-[#001C64] px-8 py-3 rounded-lg font-bold hover:scale-105 transition-transform">
              Get Started
            </button>
          </div>
        </div>

        <div class="hero-image-container relative">
          <img 
            src="@/public/images/herosectionhand.png" 
            class="hero-img w-full drop-shadow-2xl"
            alt="Payment Hand"
          />
          <div class="absolute inset-0 bg-cyan-400/20 blur-[120px] rounded-full -z-10"></div>
        </div>
      </div>
    </main>

    <div class="stats-container flex justify-between gap-8 px-[62px] py-10">
      <div class="stat-item opacity-0">
        <div class="text-3xl font-bold">3800+</div>
        <div class="text-sm text-gray-400 uppercase tracking-widest">User Active</div>
      </div>
      <div class="stat-item opacity-0">
        <div class="text-3xl font-bold">230+</div>
        <div class="text-sm text-gray-400 uppercase tracking-widest">Trusted By Company</div>
      </div>
      <div class="stat-item opacity-0">
        <div class="text-3xl font-bold">$230M+</div>
        <div class="text-sm text-gray-400 uppercase tracking-widest">Transaction</div>
      </div>
    </div>
  </div>

<!-- ---------------------------------------------------------- -->
<div class=" text-white  py-16">
  <div class="container mx-auto px-6">
    <div class="grid md:grid-cols-2 gap-16 items-center ">

      <!-- LEFT CONTENT -->
      <div class="space-y-8" ref="section1Left">
        <h2 class="text-4xl md:text-5xl font-bold leading-tight">
          You do the business,<br />
          we'll handle the money.
        </h2>

        <p class="text-gray-400 text-lg max-w-md">
          With the right credit card, you can improve your financial life by building credit,
          earning rewards and saving money. But with hundreds of credit cards on the market.
        </p>

        <button
          class="bg-cyan-400 hover:bg-cyan-500 text-black font-semibold px-8 py-3 rounded-lg transition duration-300"
        >
          Get Started
        </button>
      </div>

      <!-- RIGHT CONTENT -->
      <div class="space-y-6" ref="section1Right">

        <!-- FEATURE 1 -->
        <div
          class="feature-card flex items-start space-x-4 group hover:bg-gray-800/30 p-4 rounded-xl transition duration-300"
        >
          <div
            class="w-16 h-16 bg-cyan-400/10 rounded-full flex items-center justify-center flex-shrink-0"
          >
            <svg class="w-8 h-8 text-cyan-400" fill="currentColor" viewBox="0 0 20 20">
              <path
                d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"
              />
            </svg>
          </div>

          <div>
            <h3 class="text-xl font-semibold mb-2">Rewards</h3>
            <p class="text-gray-400">
              The best credit cards offer some tantalizing combinations of promotions and prizes.
            </p>
          </div>
        </div>

        <!-- FEATURE 2 -->
        <div
          class="feature-card flex items-start space-x-4 group hover:bg-gray-800/30 p-4 rounded-xl transition duration-300"
        >
          <div
            class="w-16 h-16 bg-cyan-400/10 rounded-full flex items-center justify-center flex-shrink-0"
          >
            <svg class="w-8 h-8 text-cyan-400" fill="currentColor" viewBox="0 0 20 20">
              <path
                fill-rule="evenodd"
                clip-rule="evenodd"
                d="M2.166 4.999A11.954 11.954 0 0010 1.944 11.954 11.954 0 0017.834 5c.11.65.166 1.32.166 2.001 0 5.225-3.34 9.67-8 11.317C5.34 16.67 2 12.225 2 7c0-.682.057-1.35.166-2.001zm11.541 3.708a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z"
              />
            </svg>
          </div>

          <div>
            <h3 class="text-xl font-semibold mb-2">100% Secured</h3>
            <p class="text-gray-400">
              We take proactive steps to make sure your information and transactions are secure.
            </p>
          </div>
        </div>

        <!-- FEATURE 3 -->
        <div
          class="feature-card flex items-start space-x-4 group hover:bg-gray-800/30 p-4 rounded-xl transition duration-300"
        >
          <div
            class="w-16 h-16 bg-cyan-400/10 rounded-full flex items-center justify-center flex-shrink-0"
          >
            <svg class="w-8 h-8 text-cyan-400" fill="currentColor" viewBox="0 0 20 20">
              <path
                d="M8 5a1 1 0 100 2h5.586l-1.293 1.293a1 1 0 001.414 1.414l3-3a1 1 0 000-1.414l-3-3a1 1 0 10-1.414 1.414L13.586 5H8zM12 15a1 1 0 100-2H6.414l1.293-1.293a1 1 0 10-1.414-1.414l-3 3a1 1 0 000 1.414l3 3a1 1 0 001.414-1.414L6.414 15H12z"
              />
            </svg>
          </div>

          <div>
            <h3 class="text-xl font-semibold mb-2">Balance Transfer</h3>
            <p class="text-gray-400">
              A balance transfer credit card can save you a lot of money in interest charges.
            </p>
          </div>
        </div>

      </div>
      <!-- END RIGHT CONTENT -->

    </div>
    <!-- END GRID -->
  </div>
  <!-- END CONTAINER -->
</div>
<!-- END SECTION -->






<!-- ---------------------------------------------------------- -->

 <div class="min-h-screen text-white py-20 overflow-hidden">
    <div class="container mx-auto px-6">

      <!-- SECTION 1 -->
      <div class="grid md:grid-cols-2 gap-16 items-center mb-32">

        <!-- TEXTE -->
        <div class="space-y-8 section-text">
          <h2 class="text-4xl md:text-5xl font-bold leading-tight">
            Find a better card deal<br />
            in few easy steps.
          </h2>

          <p class="text-gray-400 text-lg max-w-md">
            Arcu tortor, purus in mattis at sed integer faucet. Aliquet quis aliquet eget mauris tortor.
          </p>

          <button class="bg-cyan-400 hover:bg-cyan-500 text-black font-semibold px-8 py-3 rounded-lg transition">
            Get Started
          </button>
        </div>

        <!-- MOCKUP -->
        <div class="relative h-96 md:h-[500px] flex items-center justify-center phone-wrapper">
          <div class="absolute inset-0 flex items-center justify-center">
            <div class="w-80 h-80 border-2 border-cyan-400/20 rounded-full"></div>
            <div class="absolute w-96 h-96 border-2 border-cyan-400/10 rounded-full"></div>
          </div>

          <div class="relative z-10 w-64 h-[450px] bg-gradient-to-b from-gray-800 to-gray-900 rounded-3xl border-4 border-gray-700 shadow-2xl p-4 phone-mockup">
            <div class="absolute top-0 left-1/2 -translate-x-1/2 w-32 h-6 bg-gray-900 rounded-b-2xl"></div>

            <div class="h-full bg-gradient-to-br from-gray-800 to-slate-900 rounded-2xl p-4">
              <div class="flex justify-between items-center mb-4 mt-4">
                <h3 class="text-lg font-bold">Active Analysis</h3>
                <span class="text-cyan-400 text-sm">Details</span>
              </div>

              <div class="bg-gradient-to-br from-cyan-400/10 to-purple-500/10 rounded-xl p-4 mb-4 border border-cyan-400/20">
                <p class="text-sm text-gray-400">Best Cards</p>
                <p class="text-2xl font-bold">$7,000</p>
              </div>

              <svg class="w-full h-32 mb-4" viewBox="0 0 200 100">
                <path d="M0 80 Q50 20 100 40 T200 30" stroke="rgb(34,211,238)" stroke-width="2" fill="none" />
              </svg>

              <div class="grid grid-cols-4 gap-2">
                <div class="aspect-square bg-white rounded-lg"></div>
                <div class="aspect-square bg-cyan-400 rounded-lg"></div>
                <div class="aspect-square bg-white rounded-lg"></div>
                <div class="aspect-square bg-white rounded-lg"></div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- SECTION 2 -->
      <div>
        <h2 class="text-4xl md:text-5xl font-bold mb-12 testimonials-title">
          What people are<br />saying about us
        </h2>

        <div class="grid md:grid-cols-3 gap-8">
          <div
            v-for="(t, i) in testimonials"
            :key="i"
            class="testimonial-card bg-gradient-to-br from-gray-800/50 to-gray-900/50 rounded-2xl p-8 border border-gray-700/50 backdrop-blur-sm"
          >
            <p class="text-gray-300 mb-6">{{ t.text }}</p>
            <div class="flex items-center gap-3">
              <img :src="t.img" class="w-12 h-12 rounded-full object-cover" />
              <div>
                <h4 class="font-semibold">{{ t.name }}</h4>
                <p class="text-sm text-gray-400">{{ t.role }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>

    </div>
  </div>


<!-- ---------------------------------------------------------------- -->


<div class=" text-white">
    <!-- CTA Section -->
    <div class="container mx-auto px-6 py-20">
      <div class="bg-gradient-to-br from-gray-800/80 to-gray-900/80 rounded-3xl p-12 md:p-16 backdrop-blur-sm border border-gray-700/50">
        <div class="flex flex-col md:flex-row items-center justify-between gap-8">
          <div class="max-w-xl">
            <h2 class="text-3xl md:text-4xl font-bold mb-4">
              Let's try our service now!
            </h2>
            <p class="text-gray-400 text-lg">
              Everything you need to accept card payments and grow your business anywhere on the planet.
            </p>
          </div>
          
          <button class="bg-cyan-400 hover:bg-cyan-500 text-black font-semibold px-8 py-4 rounded-lg transition duration-300 whitespace-nowrap">
            Get Started
          </button>
        </div>
      </div>
    </div>

    <!-- Footer -->
    <footer class="border-t border-gray-800  bg-gradient-to-br from-gray-800/80 to-gray-900/80">
      <div class="container mx-auto px-6 py-12">
        <div class="grid grid-cols-2 md:grid-cols-5 gap-8 mb-12">
          <!-- Brand Column -->
          <div class="col-span-2 md:col-span-1">
            <div class="flex items-center space-x-2 mb-4">
              <div class="w-10 h-10 bg-gradient-to-br from-cyan-400 to-blue-500 rounded-full flex items-center justify-center">
                <span class="text-white font-bold text-xl">H</span>
              </div>
              <span class="text-2xl font-bold">PayFlow</span>
            </div>
            <p class="text-gray-400 text-sm leading-relaxed">
              A new way to make the payments easy, reliable and secure.
            </p>
          </div>

          <!-- Useful Links -->
          <div>
            <h3 class="font-semibold text-white mb-4">Useful Links</h3>
            <ul class="space-y-3">
              <li>
                <a href="#" class="text-gray-400 hover:text-cyan-400 transition text-sm">
                  Content
                </a>
              </li>
              <li>
                <a href="#" class="text-gray-400 hover:text-cyan-400 transition text-sm">
                  How it Works
                </a>
              </li>
              <li>
                <a href="#" class="text-gray-400 hover:text-cyan-400 transition text-sm">
                  Create
                </a>
              </li>
              <li>
                <a href="#" class="text-gray-400 hover:text-cyan-400 transition text-sm">
                  Explore
                </a>
              </li>
              <li>
                <a href="#" class="text-gray-400 hover:text-cyan-400 transition text-sm">
                  Terms & Services
                </a>
              </li>
            </ul>
          </div>

          <!-- Community -->
          <div>
            <h3 class="font-semibold text-white mb-4">Community</h3>
            <ul class="space-y-3">
              <li>
                <a href="#" class="text-gray-400 hover:text-cyan-400 transition text-sm">
                  Help Center
                </a>
              </li>
              <li>
                <a href="#" class="text-gray-400 hover:text-cyan-400 transition text-sm">
                  Partners
                </a>
              </li>
              <li>
                <a href="#" class="text-gray-400 hover:text-cyan-400 transition text-sm">
                  Suggestions
                </a>
              </li>
              <li>
                <a href="#" class="text-gray-400 hover:text-cyan-400 transition text-sm">
                  Blog
                </a>
              </li>
              <li>
                <a href="#" class="text-gray-400 hover:text-cyan-400 transition text-sm">
                  Newsletters
                </a>
              </li>
            </ul>
          </div>

          <!-- Partner -->
          <div>
            <h3 class="font-semibold text-white mb-4">Partner</h3>
            <ul class="space-y-3">
              <li>
                <a href="#" class="text-gray-400 hover:text-cyan-400 transition text-sm">
                  Our Partner
                </a>
              </li>
              <li>
                <a href="#" class="text-gray-400 hover:text-cyan-400 transition text-sm">
                  Become a Partner
                </a>
              </li>
            </ul>
          </div>
        </div>

        <!-- Bottom Footer -->
        <div class="pt-8 border-t border-gray-800">
          <div class="flex flex-col md:flex-row justify-between items-center gap-4">
            <!-- Copyright -->
            <p class="text-gray-400 text-sm">
              Copyright © 2026PayFlow. All Rights Reserved.
            </p>

            <!-- Social Media Icons -->
            <div class="flex items-center space-x-6">
              <a href="#" class="text-gray-400 hover:text-cyan-400 transition">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/>
                </svg>
              </a>

              <a href="#" class="text-gray-400 hover:text-cyan-400 transition">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M24 4.557c-.883.392-1.832.656-2.828.775 1.017-.609 1.798-1.574 2.165-2.724-.951.564-2.005.974-3.127 1.195-.897-.957-2.178-1.555-3.594-1.555-3.179 0-5.515 2.966-4.797 6.045-4.091-.205-7.719-2.165-10.148-5.144-1.29 2.213-.669 5.108 1.523 6.574-.806-.026-1.566-.247-2.229-.616-.054 2.281 1.581 4.415 3.949 4.89-.693.188-1.452.232-2.224.084.626 1.956 2.444 3.379 4.6 3.419-2.07 1.623-4.678 2.348-7.29 2.04 2.179 1.397 4.768 2.212 7.548 2.212 9.142 0 14.307-7.721 13.995-14.646.962-.695 1.797-1.562 2.457-2.549z"/>
                </svg>
              </a>

              <a href="#" class="text-gray-400 hover:text-cyan-400 transition">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M19.615 3.184c-3.604-.246-11.631-.245-15.23 0-3.897.266-4.356 2.62-4.385 8.816.029 6.185.484 8.549 4.385 8.816 3.6.245 11.626.246 15.23 0 3.897-.266 4.356-2.62 4.385-8.816-.029-6.185-.484-8.549-4.385-8.816zm-10.615 12.816v-8l8 3.993-8 4.007z"/>
                </svg>
              </a>

              <a href="#" class="text-gray-400 hover:text-cyan-400 transition">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M9 8h-3v4h3v12h5v-12h3.642l.358-4h-4v-1.667c0-.955.192-1.333 1.115-1.333h2.885v-5h-3.808c-3.596 0-5.192 1.583-5.192 4.615v3.385z"/>
                </svg>
              </a>

              <a href="#" class="text-gray-400 hover:text-cyan-400 transition">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M4.98 3.5c0 1.381-1.11 2.5-2.48 2.5s-2.48-1.119-2.48-2.5c0-1.38 1.11-2.5 2.48-2.5s2.48 1.12 2.48 2.5zm.02 4.5h-5v16h5v-16zm7.982 0h-4.968v16h4.969v-8.399c0-4.67 6.029-5.052 6.029 0v8.399h4.988v-10.131c0-7.88-8.922-7.593-11.018-3.714v-2.155z"/>
                </svg>
              </a>
            </div>
          </div>
        </div>
      </div>
    </footer>
  </div>









 </div>


</template>

<script setup>
import { onMounted } from 'vue';
import { gsap } from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';

gsap.registerPlugin(ScrollTrigger);

onMounted(() => {
  const tl = gsap.timeline({
    defaults: { ease: "cubic-bezier(0.25, 0.1, 0.25, 1)", duration: 1.2 }
  });

  // 1. Entrée de la Navigation (Slide down + Fade)
  tl.to(".nav-container", {
    opacity: 1,
    y: 0,
    startAt: { y: -20 },
    duration: 0.8
  });

  // 2. Révélation du Titre (Effet de masque / Stagger)
  // On anime les spans internes pour un effet de "montée" depuis le bas
  tl.from(".hero-title span span", {
    y: 100,
    rotate: 5,
    stagger: 0.15,
  }, "-=0.6");

  // 3. Éléments de texte et bouton (Fade-in + Move up)
  tl.from(".hero-reveal", {
    opacity: 0,
    y: 40,
    stagger: 0.2,
  }, "-=0.8");

  // 4. Image de droite (Scale + Subtil Floating)
  tl.from(".hero-img", {
    opacity: 0,
    scale: 0.8,
    x: 50,
    duration: 1.5,
  }, "-=1.2");

  // 5. Statistiques (Entrée progressive)
  tl.to(".stat-item", {
    opacity: 1,
    y: 0,
    startAt: { y: 30 },
    stagger: 0.2,
    duration: 0.8
  }, "-=0.5");

  // 6. Animation de flottement continue pour l'image (Micro-interaction)
  gsap.to(".hero-img", {
    y: 20,
    duration: 2.5,
    repeat: -1,
    yoyo: true,
    ease: "sine.inOut"
  });

  // 7. Micro-parallax sur l'image au scroll (Optionnel)
  gsap.to(".hero-image-container", {
    scrollTrigger: {
      trigger: ".hero-image-container",
      start: "top center",
      end: "bottom top",
      scrub: true
    },
    y: -50,
    scale: 1.05
  });
});



// Références pour les éléments DOM
const section1Left = ref(null)
const section1Right = ref(null)
const heading = ref(null)
const headingHighlight = ref(null)
const paragraph = ref(null)
const button = ref(null)
const feature1 = ref(null)
const feature2 = ref(null)
const feature3 = ref(null)

onMounted(() => {
  // Vérifier si nous sommes côté client
  if (typeof window !== 'undefined') {
    // Importer GSAP et ScrollTrigger dynamiquement
    import('gsap').then((gsapModule) => {
      const gsap = gsapModule.default || gsapModule.gsap
      
      // Importer ScrollTrigger
      import('gsap/ScrollTrigger').then((ScrollTriggerModule) => {
        const ScrollTrigger = ScrollTriggerModule.ScrollTrigger || ScrollTriggerModule.default
        
        // Enregistrer le plugin ScrollTrigger
        gsap.registerPlugin(ScrollTrigger)
        
        // Animation pour la section gauche
        if (section1Left.value) {
          gsap.fromTo(section1Left.value,
            {
              opacity: 0,
              x: -50
            },
            {
              opacity: 1,
              x: 0,
              duration: 1,
              ease: "power3.out",
              scrollTrigger: {
                trigger: section1Left.value,
                start: "top 50%",
                end: "bottom 20%",
                makers:"true",
                toggleActions: "play none none reverse"
              }
            }
          )
        }
        
        // Animation pour la section droite
        if (section1Right.value) {
          gsap.fromTo(section1Right.value,
            {
              opacity: 0,
              x: 50
            },
            {
              opacity: 1,
              x: 0,
              duration: 1,
              ease: "power3.out",
              scrollTrigger: {
                trigger: section1Right.value,
                start: "top 50%",
                end: "bottom 20%",
                toggleActions: "play none none reverse"
              }
            }
          )
        }
        
        // Animation pour le titre (séparé en deux parties)
        if (heading.value && headingHighlight.value) {
          gsap.fromTo(heading.value,
            {
              opacity: 0,
              y: 30
            },
            {
              opacity: 1,
              y: 0,
              duration: 0.8,
              delay: 0.2,
              ease: "back.out(1.7)",
              scrollTrigger: {
                trigger: heading.value,
                start: "top 90%",
                toggleActions: "play none none reverse"
              }
            }
          )
          
          gsap.fromTo(headingHighlight.value,
            {
              opacity: 0,
              scale: 0.8
            },
            {
              opacity: 1,
              scale: 1,
              duration: 0.8,
              delay: 0.4,
              ease: "power3.out",
              scrollTrigger: {
                trigger: headingHighlight.value,
                start: "top 90%",
                toggleActions: "play none none reverse"
              }
            }
          )
        }
        
        // Animation pour le paragraphe
        if (paragraph.value) {
          gsap.fromTo(paragraph.value,
            {
              opacity: 0,
              y: 20
            },
            {
              opacity: 1,
              y: 0,
              duration: 0.8,
              delay: 0.6,
              ease: "power3.out",
              scrollTrigger: {
                trigger: paragraph.value,
                start: "top 90%",
                toggleActions: "play none none reverse"
              }
            }
          )
        }
        
        // Animation pour le bouton
        if (button.value) {
          gsap.fromTo(button.value,
            {
              opacity: 0,
              scale: 0.8
            },
            {
              opacity: 1,
              scale: 1,
              duration: 0.6,
              delay: 0.8,
              ease: "elastic.out(1, 0.5)",
              scrollTrigger: {
                trigger: button.value,
                start: "top 90%",
                toggleActions: "play none none reverse"
              }
            }
          )
        }
        
        // Animation séquentielle pour les cartes de fonctionnalités
        const features = [feature1.value, feature2.value, feature3.value]
        
        features.forEach((feature, index) => {
          if (feature) {
            gsap.fromTo(feature,
              {
                opacity: 0,
                y: 40,
                scale: 0.9
              },
              {
                opacity: 1,
                y: 0,
                scale: 1,
                duration: 0.7,
                delay: index * 0.2,
                ease: "power3.out",
                scrollTrigger: {
                  trigger: feature,
                  start: "top 85%",
                  toggleActions: "play none none reverse"
                }
              }
            )
          }
        })
        
        // Animation subtile au scroll pour les cartes
        features.forEach((feature) => {
          if (feature) {
            gsap.to(feature, {
              y: -10,
              scrollTrigger: {
                trigger: feature,
                start: "top 100%",
                end: "bottom top",
                scrub: 1
              }
            })
          }
        })
        
        // Animation au hover pour les icônes des cartes
        features.forEach((feature) => {
          if (feature) {
            const icon = feature.querySelector('div:first-child')
            if (icon) {
              feature.addEventListener('mouseenter', () => {
                gsap.to(icon, {
                  rotation: 360,
                  duration: 0.6,
                  ease: "back.out(1.7)"
                })
              })
              
              feature.addEventListener('mouseleave', () => {
                gsap.to(icon, {
                  rotation: 0,
                  duration: 0.4,
                  ease: "power2.out"
                })
              })
            }
          }
        })
      })
    })
  }
})


const testimonials = [
  {
    name: 'Herman Jensen',
    role: 'Founder',
    text: 'Money is only a tool. It will take you wherever you wish.',
    img: 'https://images.unsplash.com/photo-1512436991641-6745cdb1723f'
  },
  {
    name: 'Steve Mark',
    role: 'Founder',
    text: 'Money makes your life easier.',
    img: 'https://images.unsplash.com/photo-1506794778202-cad84cf45f1d'
  },
  {
    name: 'Kenn Gallagher',
    role: 'Founder',
    text: 'People in finance are usually the richest.',
    img: 'https://images.unsplash.com/photo-1548637724-cbc39e0c8d3b'
  }
]

onMounted(() => {
  gsap.from('.section-text', {
    scrollTrigger: { trigger: '.section-text', start: 'top 80%' },
    opacity: 0,
    y: 60,
    duration: 1,
    ease: 'power3.out'
  })

  gsap.from('.phone-mockup', {
    scrollTrigger: { trigger: '.phone-wrapper', start: 'top 80%' },
    opacity: 0,
    y: 100,
    scale: 0.95,
    duration: 1.2,
    ease: 'power3.out'
  })

  gsap.from('.testimonials-title', {
    scrollTrigger: { trigger: '.testimonials-title', start: 'top 85%' },
    opacity: 0,
    y: 50,
    duration: 1
  })

  gsap.from('.testimonial-card', {
    scrollTrigger: { trigger: '.testimonial-card', start: 'top 85%' },
    opacity: 0,
    y: 40,
    stagger: 0.2,
    duration: 0.8
  })
})



const menuOpen = ref(false)

const closeMenu = () => {
  menuOpen.value = false
}









</script>

<style scoped>
@keyframes float {
  0%, 100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-20px);
  }
}

.animate-float {
  animation: float 3s ease-in-out infinite;
}
.feature-card {
  will-change: transform, opacity;
  backface-visibility: hidden;
}

/* Animation de pulsation subtile pour le bouton */
@keyframes pulse-subtle {
  0%, 100% {
    box-shadow: 0 0 0 0 rgba(34, 211, 238, 0);
  }
  50% {
    box-shadow: 0 0 0 10px rgba(34, 211, 238, 0.1);
  }
}

button {
  animation: pulse-subtle 3s infinite;
}



</style>