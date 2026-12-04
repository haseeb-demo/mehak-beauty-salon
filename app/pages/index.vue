<script setup lang="ts">
import { ref, computed } from 'vue'

const business = {
  title: 'MEHAK BEAUTY SALON',
  category: 'Beauty salon',
  rating: 4.8,
  reviewCount: 112,
  address: 'Hostel city, Lane 10 Street 3, Meherban Colony Chatta Bakhtawar, Islamabad, 44000, Pakistan',
  phone: '+92 318 5199560',
  phoneRaw: '+923185199560',
  mapLink: 'https://www.google.com/maps/place/MEHAK+BEAUTY+SALON/data=!4m7!3m6!1s0x38dfeb8dfadec7dd:0x31804a60c516f560!8m2!3d33.6575118!4d73.1566957!16s%2Fg%2F11yq6n79x7!19sChIJ3cfe-o3r3zgRYPUWxWBKgDE?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  latitude: 33.6575118,
  longitude: 73.1566957,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLe2rcPPqgyA1O8f0ueHJCGtLLULW2fpbjsiHY4qV_dGiKXeI-SBtjO0deEMQP9tHOBIFKzUbL4-lbms7X7v7bgr7KraTvrlUqSfpugEotO37rxrgcT-RHyt8ciz2eHE13xpEc6e8yThjCh6=w408-h352-k-no',
  openHours: {
    'Monday': ['Open 24 hours'],
    'Tuesday': ['Open 24 hours'],
    'Wednesday': ['Open 24 hours'],
    'Thursday': ['Open 24 hours'],
    'Friday': ['Open 24 hours'],
    'Saturday': ['Open 24 hours'],
    'Sunday': ['Open 24 hours'],
  },
  ratingDistribution: {
    5: 104,
    4: 5,
    3: 0,
    2: 0,
    1: 3,
  },
  reviews: [
    {
      name: 'Alishba Rafique',
      rating: 5,
      date: '2 weeks ago',
      text: 'I had a wonderful experience with the whitening facial! My skin feels so fresh, smooth, and glowing. The treatment was very relaxing, and I absolutely loved the results. Highly satisfied with the service and would definitely recommend it to everyone ❤️✨',
      reply: 'Thank u',
      avatar: 'https://lh3.googleusercontent.com/a-/ALV-UjXsJvuicZupOilaoYCE2Wst9LU37yTZR44r6Z1A9skLRDZBNU3NqA=s120-c-rp-mo-br100',
    },
    {
      name: 'Pure soul 5670',
      rating: 4,
      date: 'a month ago',
      text: 'Amazing experience specially the efforts made by super talented and all rounder staff....satisfied with the services specially the way you ve guided and provided me options for hair color Mx plus the way you n your staff treat customers is truely amazing.....very good experience',
      reply: 'Thank u ☺️',
      avatar: 'https://lh3.googleusercontent.com/a-/ALV-UjW79EPEy5AkdYtw5KK08pTf1lYNBiUWOjgtpa8aHkAYbaieEho=s120-c-rp-mo-br100',
    },
    {
      name: 'Faryal Masood',
      rating: 5,
      date: 'a month ago',
      text: 'The staff was very friendly and expert. The final look was just perfect and the environment was very clean and comfortable. Best thing is their prices are very reasonable even for students. Highly Recommended! 5/5',
      reply: 'Thank u Faryal',
      avatar: 'https://lh3.googleusercontent.com/a/ACg8ocIXcOFAn26KCvlLQWKYtUf2fTd0v1eDQjRLjVlRjNrxDx0ZfA=s120-c-rp-mo-br100',
    },
    {
      name: 'Wasna Masood',
      rating: 5,
      date: 'a month ago',
      text: 'Amazing service at very reasonable prices! The work is excellent and the owner is such a sweet and cooperative person. Loved it\nHighly recommended',
      reply: 'Thank u',
      avatar: 'https://lh3.googleusercontent.com/a/ACg8ocIe2mYf9s9z-mbKMV9B7Qg2zsKxjHRCe-x11FVtZkxd0Kl7Xg=s120-c-rp-mo-br100',
    },
    {
      name: 'Saiqa Abbasi',
      rating: 5,
      date: '2 months ago',
      text: 'Amazing service quality. The best thing about them is the personalized touch they give to every customer and guide you so well. Mehak beauty salon always feels like home where i can go and get all the pampering done.\nRawalpindi',
      reply: 'Thank u',
      avatar: 'https://lh3.googleusercontent.com/a/ACg8ocJFJLou1BnK-LPJ8XN4Qcsj1rpTmhr27iJTbmsjWS3Vk4xVYg=s120-c-rp-mo-br100',
    },
  ],
}

useSeoMeta({
  title: `${business.title} | Premier Beauty Salon in Islamabad`,
  description: `Experience top-rated skincare, whitening facials, hair coloring, and styling at ${business.title} in Islamabad. Student-friendly rates, expert care, open 24/7.`,
  ogTitle: `${business.title} - Beauty & Skincare Salon Islamabad`,
  ogDescription: `Rated ${business.rating}/5 from ${business.reviewCount} Google reviews. Professional whitening facials, hair coloring & personalized beauty pampering.`,
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

const isMobileMenuOpen = ref(false)

const services = [
  {
    id: 'facials',
    title: 'Whitening & Glowing Facials',
    description: 'Deep cleansing and relaxing facial treatments designed to leave your skin feeling fresh, remarkably smooth, and glowing with natural beauty.',
    badge: 'Most Popular',
  },
  {
    id: 'hair-color',
    title: 'Hair Color & Custom Mixing',
    description: 'Expert guidance on shade selection, hair color mixing, and post-color care treatments tailored specifically to your preferences.',
    badge: 'Specialist',
  },
  {
    id: 'hair-styling',
    title: 'Hair Styling & Cutting',
    description: 'Precision haircuts and finishing styles for everyday elegance, party glam, or modern everyday hair maintainance.',
  },
  {
    id: 'pampering',
    title: 'Personalized Pampering',
    description: 'A cozy, home-like salon environment offering individualized attention so every client feels pampered and valued.',
  },
]

const features = [
  {
    title: 'Student-Friendly Pricing',
    description: 'Affordable, highly reasonable service packages tailored to students and budget-conscious beauty enthusiasts.',
  },
  {
    title: 'Open 24/7 Access',
    description: 'Flexibility to schedule your pampering sessions whenever it suits your personal routine or busy work day.',
  },
  {
    title: 'Expert & Caring Staff',
    description: 'A welcoming, cooperative team dedicated to gentle consultations, clean environments, and stellar results.',
  },
  {
    title: 'Personalized Touch',
    description: 'Detailed client guidance ensuring every facial, color selection, and haircut matches your unique personality.',
  },
]

const currentDayName = computed(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  return days[new Date().getDay()]
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans antialiased selection:bg-rose-100 selection:text-rose-900">
    <!-- Top Announcement Bar -->
    <div class="bg-rose-900 text-rose-100 px-4 py-2 text-xs sm:text-sm font-medium text-center flex items-center justify-center gap-2">
      <span class="inline-block w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
      <span>Open 24/7 for appointments & walk-ins in Islamabad | Student-friendly rates available</span>
    </div>

    <!-- Header / Navigation -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-rose-100 transition-all duration-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Brand -->
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center font-serif font-bold text-xl border border-rose-200 group-hover:scale-105 transition-transform">
            M
          </div>
          <div>
            <span class="font-serif font-bold text-lg sm:text-xl tracking-tight text-gray-900 block leading-none group-hover:text-rose-700 transition-colors">
              MEHAK
            </span>
            <span class="text-[10px] tracking-widest uppercase font-semibold text-rose-600">Beauty Salon</span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-700">
          <a href="#about" class="hover:text-rose-700 transition-colors">About Us</a>
          <a href="#services" class="hover:text-rose-700 transition-colors">Services</a>
          <a href="#why-us" class="hover:text-rose-700 transition-colors">Why Choose Us</a>
          <a href="#reviews" class="hover:text-rose-700 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-rose-700 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-rose-700 transition-colors">Location</a>
        </nav>

        <!-- CTA Action Desktop -->
        <div class="hidden sm:flex items-center gap-4">
          <a
            :href="`tel:${business.phoneRaw}`"
            class="inline-flex items-center justify-center px-5 py-2.5 rounded-full text-sm font-medium text-white bg-rose-700 hover:bg-rose-800 focus:outline-none focus:ring-2 focus:ring-rose-500 focus:ring-offset-2 transition-all shadow-sm hover:shadow"
          >
            <svg class="w-4 h-4 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
            </svg>
            Call Salon
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden p-2 text-gray-600 hover:text-gray-900 focus:outline-none"
          @click="isMobileMenuOpen = !isMobileMenuOpen"
          :aria-expanded="isMobileMenuOpen"
          aria-label="Toggle navigation menu"
        >
          <svg v-if="!isMobileMenuOpen" class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
          <svg v-else class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- Mobile Dropdown -->
      <div v-if="isMobileMenuOpen" class="md:hidden border-b border-rose-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="isMobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-rose-700">About Us</a>
        <a href="#services" @click="isMobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-rose-700">Services</a>
        <a href="#why-us" @click="isMobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-rose-700">Why Choose Us</a>
        <a href="#reviews" @click="isMobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-rose-700">Reviews</a>
        <a href="#hours" @click="isMobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-rose-700">Hours</a>
        <a href="#contact" @click="isMobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-rose-700">Location</a>
        <div class="pt-2">
          <a
            :href="`tel:${business.phoneRaw}`"
            class="w-full inline-flex items-center justify-center px-4 py-3 rounded-full text-base font-medium text-white bg-rose-700 hover:bg-rose-800"
          >
            Call Salon Now (+92 318 5199560)
          </a>
        </div>
      </div>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative bg-gradient-to-b from-rose-50/60 via-rose-50/30 to-white pt-12 pb-20 lg:pt-20 lg:pb-28 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <!-- Left Text Content -->
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <!-- Rating Pill -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-rose-100/80 border border-rose-200 text-rose-900 text-xs sm:text-sm font-medium">
                <div class="flex text-amber-500">
                  <span v-for="i in 5" :key="i" class="text-sm">★</span>
                </div>
                <span class="font-bold text-gray-900">{{ business.rating }}</span>
                <span class="text-gray-600">({{ business.reviewCount }} verified Google reviews)</span>
              </div>

              <!-- Main Heading -->
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-extrabold text-gray-900 tracking-tight leading-[1.15]">
                Your Sanctuary for <span class="text-rose-700 underline decoration-rose-200 underline-offset-8">Glowing Skin</span> & Hair Perfection
              </h1>

              <!-- Subheading / Description -->
              <p class="text-lg sm:text-xl text-gray-600 max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed">
                Welcome to <strong class="text-gray-900 font-semibold">Mehak Beauty Salon</strong> in Islamabad. We specialize in relaxing whitening facials, hair color mixing, haircuts, and pampering treatments in a cozy, clean environment at student-friendly prices.
              </p>

              <!-- Quick Attributes -->
              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-y-2 gap-x-6 text-sm text-gray-600 pt-1 font-medium">
                <span class="flex items-center gap-1.5">
                  <svg class="w-4 h-4 text-rose-600" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd" />
                  </svg>
                  Whitening Facials & Skincare
                </span>
                <span class="flex items-center gap-1.5">
                  <svg class="w-4 h-4 text-rose-600" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd" />
                  </svg>
                  Hair Color Experts
                </span>
                <span class="flex items-center gap-1.5">
                  <svg class="w-4 h-4 text-rose-600" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd" />
                  </svg>
                  Student Discounts
                </span>
              </div>

              <!-- Hero CTA Buttons -->
              <div class="pt-4 flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <a
                  :href="`tel:${business.phoneRaw}`"
                  class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 rounded-full text-base font-semibold text-white bg-rose-700 hover:bg-rose-800 transition-all shadow-md hover:shadow-lg focus:outline-none focus:ring-2 focus:ring-rose-500 focus:ring-offset-2"
                >
                  <svg class="w-5 h-5 mr-2.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                  </svg>
                  Call {{ business.phone }}
                </a>
                <a
                  :href="business.mapLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full sm:w-auto inline-flex items-center justify-center px-7 py-4 rounded-full text-base font-medium text-gray-700 bg-white border border-gray-300 hover:bg-gray-50 transition-colors shadow-sm"
                >
                  <svg class="w-5 h-5 mr-2 text-rose-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                  </svg>
                  Get Directions
                </a>
              </div>
            </div>

            <!-- Right Hero Image / Thumbnail Frame -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <!-- Background decorative border ring -->
                <div class="absolute -inset-4 rounded-3xl bg-gradient-to-r from-rose-200 to-amber-100 opacity-60 blur-xl"></div>
                
                <div class="relative rounded-2xl bg-white p-3 shadow-xl border border-rose-100 overflow-hidden">
                  <img
                    :src="business.thumbnail"
                    :alt="`${business.title} exterior and salon showcase`"
                    class="w-full h-80 sm:h-96 object-cover rounded-xl"
                  />
                  <!-- Floating Badge overlay -->
                  <div class="absolute bottom-6 left-6 right-6 bg-white/95 backdrop-blur-md p-4 rounded-xl border border-rose-100 shadow-lg flex items-center justify-between">
                    <div>
                      <p class="text-xs text-gray-500 font-medium">Located in</p>
                      <p class="text-sm font-bold text-gray-900">Hostel City, Chatta Bakhtawar</p>
                    </div>
                    <div class="text-right">
                      <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-semibold bg-emerald-100 text-emerald-800">
                        Open 24 Hours
                      </span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Trust Bar / Key Highlights -->
      <section class="bg-rose-900 text-white py-8 border-y border-rose-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-2">
              <div class="text-3xl sm:text-4xl font-serif font-bold text-rose-200">4.8 / 5</div>
              <div class="text-xs sm:text-sm text-rose-100 mt-1">112 Verified Google Reviews</div>
            </div>
            <div class="p-2">
              <div class="text-3xl sm:text-4xl font-serif font-bold text-rose-200">24 / 7</div>
              <div class="text-xs sm:text-sm text-rose-100 mt-1">Open All Day & Night</div>
            </div>
            <div class="p-2">
              <div class="text-3xl sm:text-4xl font-serif font-bold text-rose-200">100%</div>
              <div class="text-xs sm:text-sm text-rose-100 mt-1">Friendly & Helpful Staff</div>
            </div>
            <div class="p-2">
              <div class="text-3xl sm:text-4xl font-serif font-bold text-rose-200">Affordable</div>
              <div class="text-xs sm:text-sm text-rose-100 mt-1">Reasonable Student Rates</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <!-- Left Copy -->
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 text-rose-700 text-sm font-semibold tracking-wide uppercase">
                <span class="w-8 h-px bg-rose-600"></span>
                About Mehak Beauty Salon
              </div>

              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-gray-900 leading-tight">
                Where Personalized Care Meets Refreshing Beauty
              </h2>

              <p class="text-gray-600 text-base sm:text-lg leading-relaxed">
                At <strong class="text-gray-900">Mehak Beauty Salon</strong>, we believe every visitor deserves to feel comfortable, relaxed, and truly valued. Located conveniently near Hostel City in Chatta Bakhtawar, Islamabad, our salon provides a clean, welcoming environment that feels just like home.
              </p>

              <p class="text-gray-600 text-base leading-relaxed">
                Whether you are coming in for a deeply relaxing whitening facial, seeking professional guidance on hair coloring, or looking for a modern hair restyle, our sweet and expert team pays dedicated attention to your unique skin type and style needs.
              </p>

              <!-- Feature bullets -->
              <div class="grid sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 p-3 rounded-lg bg-rose-50/60 border border-rose-100">
                  <svg class="w-5 h-5 text-rose-700 mt-0.5 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                  </svg>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-sm">Clean & Comfortable</h3>
                    <p class="text-xs text-gray-600">Hygiene-first sanctuary designed for complete relaxation.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-3 rounded-lg bg-rose-50/60 border border-rose-100">
                  <svg class="w-5 h-5 text-rose-700 mt-0.5 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                  </svg>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-sm">Personal Consultation</h3>
                    <p class="text-xs text-gray-600">Expert guidance on skin tone & hair color selection.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Showcase Card -->
            <div class="bg-gradient-to-br from-rose-50 to-amber-50/40 p-8 rounded-3xl border border-rose-100 relative">
              <div class="space-y-6">
                <div class="flex items-center gap-4">
                  <div class="w-12 h-12 rounded-full bg-rose-700 text-white flex items-center justify-center font-serif text-2xl font-bold">
                    M
                  </div>
                  <div>
                    <h3 class="font-serif font-bold text-gray-900 text-xl">MEHAK BEAUTY SALON</h3>
                    <p class="text-xs text-gray-500"> Islamabad, Pakistan</p>
                  </div>
                </div>

                <blockquote class="text-gray-700 italic border-l-4 border-rose-400 pl-4 py-1 text-sm sm:text-base">
                  "Mehak beauty salon always feels like home where I can go and get all the pampering done with personalized touch."
                </blockquote>

                <div class="pt-4 border-t border-rose-200/60 flex items-center justify-between text-xs text-gray-600">
                  <span>Verified Guest Feedback</span>
                  <span class="font-bold text-rose-800">5.0 ★ Rating</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-rose-50/40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-xs sm:text-sm font-semibold text-rose-700 tracking-wider uppercase">Our Offerings & Specialties</h2>
            <p class="font-serif text-3xl sm:text-4xl font-bold text-gray-900 mt-2">Services Crafted For Your Radiance</p>
            <p class="text-gray-600 text-base mt-4">
              Explore our primary beauty treatments, praised by customers for exceptional results and budget-conscious pricing.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div
              v-for="service in services"
              :key="service.id"
              class="bg-white p-8 rounded-2xl border border-rose-100 shadow-sm hover:shadow-md transition-shadow relative flex flex-col justify-between"
            >
              <div>
                <div v-if="service.badge" class="absolute top-4 right-4">
                  <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-rose-100 text-rose-800">
                    {{ service.badge }}
                  </span>
                </div>
                <div class="w-12 h-12 rounded-xl bg-rose-100 text-rose-700 flex items-center justify-center mb-6">
                  <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6m0 0v6m0-6h6m-6 0H6" />
                  </svg>
                </div>
                <h3 class="font-serif font-bold text-xl text-gray-900 mb-3">{{ service.title }}</h3>
                <p class="text-gray-600 text-sm leading-relaxed mb-6">{{ service.description }}</p>
              </div>

              <div>
                <a
                  :href="`tel:${business.phoneRaw}`"
                  class="inline-flex items-center text-sm font-semibold text-rose-700 hover:text-rose-900 group"
                >
                  Inquire Now
                  <svg class="w-4 h-4 ml-1 group-hover:translate-x-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
                  </svg>
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section id="why-us" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-xs sm:text-sm font-semibold text-rose-700 tracking-wider uppercase">The Mehak Distinction</h2>
            <p class="font-serif text-3xl sm:text-4xl font-bold text-gray-900 mt-2">Why Clients Love Visiting Us</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="(feat, idx) in features" :key="idx" class="p-6 rounded-2xl bg-gray-50 border border-gray-100 hover:border-rose-200 transition-colors">
              <div class="w-10 h-10 rounded-full bg-rose-700 text-white font-serif font-bold flex items-center justify-center mb-4 text-sm">
                0{{ idx + 1 }}
              </div>
              <h3 class="font-semibold text-gray-900 text-lg mb-2">{{ feat.title }}</h3>
              <p class="text-gray-600 text-sm leading-relaxed">{{ feat.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-20 bg-rose-50/30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12">
            <div>
              <h2 class="text-xs sm:text-sm font-semibold text-rose-700 tracking-wider uppercase">Real Reviews</h2>
              <p class="font-serif text-3xl sm:text-4xl font-bold text-gray-900 mt-1">What Our Customers Say</p>
            </div>
            <div class="mt-4 md:mt-0 flex items-center gap-3">
              <div class="text-right">
                <div class="font-bold text-gray-900 text-lg">{{ business.rating }} out of 5 Stars</div>
                <div class="text-xs text-gray-500">Based on {{ business.reviewCount }} Google reviews</div>
              </div>
              <div class="w-12 h-12 rounded-full bg-amber-100 text-amber-700 flex items-center justify-center font-bold text-lg">
                ★
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(review, index) in business.reviews"
              :key="index"
              class="bg-white p-6 rounded-2xl border border-rose-100 shadow-sm flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center justify-between mb-4">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="review.avatar"
                      :src="review.avatar"
                      :alt="review.name"
                      class="w-10 h-10 rounded-full object-cover bg-rose-100"
                    />
                    <div v-else class="w-10 h-10 rounded-full bg-rose-200 text-rose-800 font-bold flex items-center justify-center text-sm">
                      {{ review.name.charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-semibold text-gray-900 text-sm">{{ review.name }}</h3>
                      <span class="text-xs text-gray-400">{{ review.date }}</span>
                    </div>
                  </div>
                  <div class="flex text-amber-400 text-xs">
                    <span v-for="s in review.rating" :key="s">★</span>
                  </div>
                </div>

                <p class="text-gray-600 text-sm leading-relaxed italic mb-4">
                  "{{ review.text }}"
                </p>
              </div>

              <div v-if="review.reply" class="pt-3 border-t border-gray-100 bg-rose-50/50 p-3 rounded-lg text-xs text-gray-600">
                <span class="font-semibold text-rose-800">Response from Owner:</span> {{ review.reply }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Status Section -->
      <section id="hours" class="py-20 bg-white border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-4xl mx-auto bg-gradient-to-br from-rose-900 to-rose-950 text-white rounded-3xl p-8 sm:p-12 shadow-xl">
            <div class="grid md:grid-cols-2 gap-8 items-center">
              <div>
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-800/80 text-rose-200 text-xs font-semibold mb-4">
                  <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                  24/7 Availability
                </div>
                <h2 class="font-serif text-3xl font-bold text-white mb-4">Always Ready To Welcome You</h2>
                <p class="text-rose-100 text-sm leading-relaxed mb-6">
                  Mehak Beauty Salon operates 24 hours a day, 7 days a week. Walk in anytime or call ahead to secure your personalized consultation slot.
                </p>
                <a
                  :href="`tel:${business.phoneRaw}`"
                  class="inline-flex items-center px-6 py-3 rounded-full bg-white text-rose-900 font-semibold text-sm hover:bg-rose-50 transition-colors shadow-sm"
                >
                  Call {{ business.phone }}
                </a>
              </div>

              <div class="bg-white/10 backdrop-blur-md rounded-2xl p-6 border border-white/10 space-y-3">
                <div
                  v-for="(slots, day) in business.openHours"
                  :key="day"
                  class="flex items-center justify-between text-sm py-1 border-b border-white/10 last:border-0"
                  :class="{ 'font-bold text-rose-200': day === currentDayName }"
                >
                  <span class="flex items-center gap-2">
                    {{ day }}
                    <span v-if="day === currentDayName" class="text-[10px] bg-rose-700 px-2 py-0.5 rounded text-white font-normal">Today</span>
                  </span>
                  <span>{{ slots[0] }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Directions -->
      <section id="contact" class="py-20 bg-rose-50/40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div>
                <h2 class="text-xs sm:text-sm font-semibold text-rose-700 tracking-wider uppercase">Visit Salon</h2>
                <p class="font-serif text-3xl sm:text-4xl font-bold text-gray-900 mt-1">Our Location</p>
              </div>

              <div class="space-y-4">
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center flex-shrink-0 mt-1">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                    </svg>
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-base">Full Address</h3>
                    <p class="text-gray-600 text-sm mt-1 leading-relaxed">{{ business.address }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center flex-shrink-0 mt-1">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                    </svg>
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-base">Phone Number</h3>
                    <p class="text-gray-600 text-sm mt-1">
                      <a :href="`tel:${business.phoneRaw}`" class="text-rose-700 hover:underline font-medium">
                        {{ business.phone }}
                      </a>
                    </p>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a
                  :href="business.mapLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center px-6 py-3.5 rounded-full bg-rose-700 hover:bg-rose-800 text-white font-semibold text-sm transition-colors shadow-sm"
                >
                  Open in Google Maps
                  <svg class="w-4 h-4 ml-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
                  </svg>
                </a>
              </div>
            </div>

            <!-- Map View Placeholder / Directions card -->
            <div class="lg:col-span-7">
              <div class="bg-white p-4 rounded-3xl border border-rose-100 shadow-md overflow-hidden">
                <div class="relative bg-gray-100 rounded-2xl h-80 sm:h-96 flex flex-col items-center justify-center text-center p-6 border border-gray-200">
                  <!-- Decorative Map Icon -->
                  <div class="w-16 h-16 rounded-full bg-rose-100 text-rose-700 flex items-center justify-center mb-4 shadow-sm">
                    <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7" />
                    </svg>
                  </div>

                  <h3 class="font-serif font-bold text-gray-900 text-xl mb-2">{{ business.title }}</h3>
                  <p class="text-sm text-gray-600 max-w-md mb-6 leading-relaxed">
                    Hostel city, Lane 10 Street 3, Meherban Colony Chatta Bakhtawar, Islamabad
                  </p>

                  <a
                    :href="business.mapLink"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="px-6 py-3 rounded-full bg-rose-700 text-white font-medium text-sm hover:bg-rose-800 transition-colors shadow"
                  >
                    Get Navigation Directions
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-12 border-t border-gray-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-8 mb-12">
          <!-- Col 1: Brand -->
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="w-8 h-8 rounded-full bg-rose-700 text-white flex items-center justify-center font-serif font-bold text-base">
                M
              </div>
              <span class="font-serif font-bold text-xl text-white tracking-tight">MEHAK BEAUTY SALON</span>
            </div>
            <p class="text-sm text-gray-400 max-w-sm leading-relaxed">
              Premier beauty & skincare sanctuary in Islamabad. Professional whitening facials, hair coloring, haircuts, and pampering care at student-friendly prices.
            </p>
          </div>

          <!-- Col 2: Navigation -->
          <div>
            <h4 class="text-white font-semibold text-sm mb-4">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Salon</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Beauty Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Get Directions</a></li>
            </ul>
          </div>

          <!-- Col 3: Contact Summary -->
          <div>
            <h4 class="text-white font-semibold text-sm mb-4">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <li>
                <a :href="`tel:${business.phoneRaw}`" class="hover:text-rose-400 transition-colors">
                  {{ business.phone }}
                </a>
              </li>
              <li>Hostel city, Lane 10 Street 3</li>
              <li>Chatta Bakhtawar, Islamabad</li>
              <li class="text-rose-400 font-medium">Open 24/7</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-gray-800 text-xs text-gray-500 flex flex-col sm:flex-row justify-between items-center gap-4">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Islamabad, Pakistan</p>
        </div>
      </div>
    </footer>
  </div>
</template>
