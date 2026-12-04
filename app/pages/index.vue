<script setup lang="ts">
import { computed } from 'vue'

/**
 * Business Data Source
 */
const business = {
  title: "MEHAK BEAUTY SALON",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Hostel city, Lane 10 Street 3, Meherban Colony Chatta Bakhtawar, Islamabad, 44000, Pakistan",
  phone: "+92 318 5199560",
  review_rating: 4.8,
  review_count: 112,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLe2rcPPqgyA1O8f0ueHJCGtLLULW2fpbjsiHY4qV_dGiKXeI-SBtjO0deEMQP9tHOBIFKzUbL4-lbms7X7v7bgr7KraTvrlUqSfpugEotO37rxrgcT-RHyt8ciz2eHE13xpEc6e8yThjCh6=w408-h352-k-no",
  latitude: 33.6575118,
  longitude: 73.1566957,
  open_hours: {
    "Monday": ["Open 24 hours"],
    "Tuesday": ["Open 24 hours"],
    "Wednesday": ["Open 24 hours"],
    "Thursday": ["Open 24 hours"],
    "Friday": ["Open 24 hours"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["Open 24 hours"]
  },
  user_reviews: [
    {
      Name: "Alishba Rafique",
      Rating: 5,
      Description: "I had a wonderful experience with the whitening facial! My skin feels so fresh, smooth, and glowing. The treatment was very relaxing, and I absolutely loved the results.",
      When: "2 weeks ago"
    },
    {
      Name: "Pure soul 5670",
      Rating: 4,
      Description: "Amazing experience specially the efforts made by super talented and all rounder staff....satisfied with the services specially the way you ve guided and provided me options for hair color.",
      When: "a month ago"
    },
    {
      Name: "Faryal Masood",
      Rating: 5,
      Description: "The staff was very friendly and expert. The final look was just perfect and the environment was very clean and comfortable. Best thing is their prices are very reasonable.",
      When: "a month ago"
    },
    {
      Name: "Wasna Masood",
      Rating: 5,
      Description: "Amazing service at very reasonable prices! The work is excellent and the owner is such a sweet and cooperative person. Highly recommended.",
      When: "a month ago"
    }
  ],
  maps_link: "https://www.google.com/maps/place/MEHAK+BEAUTY+SALON/data=!4m7!3m6!1s0x38dfeb8dfadec7dd:0x31804a60c516f560!8m2!3d33.6575118!4d73.1566957!16s%2Fg%2F11yq6n79x7!19sChIJ3cfe-o3r3zgRYPUWxWBKgDE?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1"
}

/**
 * Derived Services (based on customer feedback/reviews)
 */
const services = [
  {
    title: 'Whitening Facials',
    description: 'Expert facial treatments for glowing, smooth, and fresh skin.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Professional Hair Color',
    description: 'A wide range of color options guided by our talented styling staff.',
    icon: 'i-lucide-palette'
  },
  {
    title: 'Bridal & Party Makeup',
    description: 'Perfect final looks for your special occasions and events.',
    icon: 'i-lucide-heart'
  },
  {
    title: 'Student-Friendly Styling',
    description: 'Expert beauty services at reasonable prices designed for everyone.',
    icon: 'i-lucide-graduation-cap'
  }
]

/**
 * SEO & Metadata
 */
useSeoMeta({
  title: `${business.title} | Premium ${business.category} in Islamabad`,
  description: `Experience the best ${business.category.toLowerCase()} services in Islamabad. MEHAK BEAUTY SALON offers professional facials, hair coloring, and makeup at student-friendly prices. Open 24/7.`,
  ogTitle: business.title,
  ogDescription: `Professional beauty services in Islamabad. 4.8 star rated salon open 24/7.`,
  ogImage: business.thumbnail,
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en'
  },
  link: [
    { rel: 'canonical', href: business.maps_link }
  ]
})

// MANDATORY: Never remove or modify this call.
defineOgImage('BusinessInfo.takumi', {}, {
  key: 'og',
  width: 1200,
  height: 630,
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800,
})

/**
 * Navigation State
 */
const isMobileMenuOpen = ref(false)
const navLinks = [
  { name: 'Home', href: '#' },
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
]

/**
 * Formatting Utilities
 */
const formatRating = (val: number) => val.toFixed(1)

const scrollTo = (id: string) => {
  isMobileMenuOpen.value = false
  const el = document.querySelector(id)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-rose-100 selection:text-rose-900">
    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="w-10 h-10 bg-rose-600 rounded-full flex items-center justify-center text-white font-serif text-xl">M</div>
          <span class="text-xl font-bold tracking-tight text-gray-900">{{ business.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" @click.prevent="scrollTo(link.href)" class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors">
            {{ link.name }}
          </a>
          <UButton
            icon="i-lucide-phone"
            size="lg"
            color="rose"
            class="rounded-full px-6"
            :to="`tel:${business.phone}`"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <div class="md:hidden">
          <UButton
            variant="ghost"
            color="gray"
            :icon="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'"
            @click="isMobileMenuOpen = !isMobileMenuOpen"
          />
        </div>
      </nav>

      <!-- Mobile Nav -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMobileMenuOpen" class="md:hidden bg-white border-b border-gray-100 absolute w-full left-0 px-4 py-6 shadow-xl">
          <div class="flex flex-col gap-4">
            <a v-for="link in navLinks" :key="link.name" :href="link.href" @click.prevent="scrollTo(link.href)" class="text-lg font-medium text-gray-700 py-2 border-b border-gray-50">
              {{ link.name }}
            </a>
            <UButton
              block
              size="xl"
              color="rose"
              class="mt-2"
              :to="`tel:${business.phone}`"
            >
              Call Now
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 lg:pt-24 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="space-y-8">
              <div class="inline-flex items-center gap-2 px-3 py-1 bg-rose-50 border border-rose-100 rounded-full text-rose-700 text-sm font-semibold">
                <UIcon name="i-lucide-star-filled" class="w-4 h-4 text-rose-500" />
                <span>{{ formatRating(business.review_rating) }} ({{ business.review_count }} Reviews)</span>
              </div>
              
              <h1 class="text-5xl lg:text-7xl font-extrabold text-gray-900 tracking-tight leading-tight">
                Enhance Your <br/>
                <span class="text-rose-600">Natural Beauty</span>
              </h1>
              
              <p class="text-xl text-gray-600 leading-relaxed max-w-xl">
                Experience luxury beauty care in the heart of Islamabad. From rejuvenating whitening facials to expert hair coloring, we provide personalized styling at student-friendly prices.
              </p>

              <div class="flex flex-col sm:flex-row gap-4 pt-4">
                <UButton
                  size="xl"
                  color="rose"
                  class="rounded-full px-10 py-4 text-lg font-semibold shadow-lg shadow-rose-200"
                  :to="`tel:${business.phone}`"
                >
                  Book Appointment
                </UButton>
                <UButton
                  size="xl"
                  variant="outline"
                  color="gray"
                  class="rounded-full px-10 py-4 text-lg font-semibold border-2"
                  @click="scrollTo('#services')"
                >
                  View Services
                </UButton>
              </div>

              <div class="flex items-center gap-6 pt-6">
                <div class="flex -space-x-3">
                  <div v-for="i in 4" :key="i" class="w-12 h-12 rounded-full border-4 border-white bg-gray-100 flex items-center justify-center overflow-hidden">
                    <img :src="`https://i.pravatar.cc/100?u=${i}`" alt="Customer" class="w-full h-full object-cover" />
                  </div>
                </div>
                <p class="text-sm text-gray-500 font-medium">
                  Trusted by <span class="text-gray-900 font-bold">100+</span> regular clients
                </p>
              </div>
            </div>

            <div class="relative">
              <div class="absolute -top-12 -right-12 w-64 h-64 bg-rose-100 rounded-full blur-3xl opacity-50"></div>
              <div class="absolute -bottom-12 -left-12 w-64 h-64 bg-rose-200 rounded-full blur-3xl opacity-50"></div>
              
              <div class="relative rounded-3xl overflow-hidden shadow-2xl border-8 border-white transform lg:rotate-2 hover:rotate-0 transition-transform duration-500">
                <img 
                  :src="business.thumbnail" 
                  :alt="business.title"
                  class="w-full h-[500px] object-cover"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/40 via-transparent to-transparent"></div>
                <div class="absolute bottom-6 left-6 right-6 bg-white/90 backdrop-blur p-4 rounded-xl shadow-lg flex items-center justify-between">
                  <div>
                    <p class="text-xs uppercase tracking-widest text-gray-500 font-bold">Available Now</p>
                    <p class="text-lg font-bold text-gray-900">Open 24/7</p>
                  </div>
                  <UIcon name="i-lucide-clock" class="w-8 h-8 text-rose-600" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Trust Stats -->
      <section class="bg-gray-50 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-4xl font-black text-rose-600">4.8</p>
              <p class="text-sm font-bold text-gray-500 uppercase tracking-widest mt-1">Rating</p>
            </div>
            <div class="text-center">
              <p class="text-4xl font-black text-rose-600">24/7</p>
              <p class="text-sm font-bold text-gray-500 uppercase tracking-widest mt-1">Open</p>
            </div>
            <div class="text-center">
              <p class="text-4xl font-black text-rose-600">110+</p>
              <p class="text-sm font-bold text-gray-500 uppercase tracking-widest mt-1">Reviews</p>
            </div>
            <div class="text-center">
              <p class="text-4xl font-black text-rose-600">Islamabad</p>
              <p class="text-sm font-bold text-gray-500 uppercase tracking-widest mt-1">Location</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-20 items-center">
            <div class="order-2 lg:order-1 relative">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="h-64 rounded-2xl overflow-hidden bg-rose-50">
                    <img :src="business.thumbnail" alt="Salon Interior" class="w-full h-full object-cover opacity-80" />
                  </div>
                  <div class="h-48 bg-rose-600 rounded-2xl flex flex-col items-center justify-center text-white p-6 text-center">
                    <UIcon name="i-lucide-users" class="w-10 h-10 mb-2" />
                    <p class="font-bold text-lg">Expert Staff</p>
                    <p class="text-xs text-rose-100">Super talented & cooperative</p>
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="h-48 bg-gray-100 rounded-2xl p-6 flex flex-col justify-end">
                    <p class="text-gray-900 font-bold italic">"Feels like home where I can get all the pampering done."</p>
                    <p class="text-xs text-gray-500 mt-2">— Saiqa Abbasi</p>
                  </div>
                  <div class="h-64 rounded-2xl overflow-hidden bg-rose-50">
                    <img :src="business.thumbnail" alt="Treatment" class="w-full h-full object-cover opacity-80 grayscale" />
                  </div>
                </div>
              </div>
            </div>

            <div class="order-1 lg:order-2 space-y-6">
              <h2 class="text-sm font-black text-rose-600 uppercase tracking-[0.2em]">Our Story</h2>
              <h3 class="text-4xl font-bold text-gray-900 leading-tight">A Haven of Beauty & Comfort in Meherban Colony</h3>
              <p class="text-lg text-gray-600">
                At {{ business.title }}, we believe that high-quality beauty care should be accessible to everyone. Our salon is more than just a place for treatments; it's a comfortable and clean environment where customers feel right at home.
              </p>
              <p class="text-lg text-gray-600">
                Founded with a passion for personalized care, our super talented staff goes the extra mile to guide you and provide options that best suit your individual style. Whether you're a student looking for reasonable prices or seeking a premium bridal look, we are here to serve you 24/7.
              </p>
              <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-6">
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="w-4 h-4 text-rose-600" />
                  </div>
                  <p class="font-medium text-gray-700">Student-friendly pricing</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="w-4 h-4 text-rose-600" />
                  </div>
                  <p class="font-medium text-gray-700">Clean & hygienic environment</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="w-4 h-4 text-rose-600" />
                  </div>
                  <p class="font-medium text-gray-700">24/7 Availability</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-rose-100 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="w-4 h-4 text-rose-600" />
                  </div>
                  <p class="font-medium text-gray-700">Personalized consultations</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-sm font-black text-rose-600 uppercase tracking-[0.2em]">Our Expertise</h2>
            <h3 class="text-4xl font-bold text-gray-900">Premium Salon Services</h3>
            <p class="text-lg text-gray-600">We offer a wide range of beauty treatments delivered by our expert and friendly staff.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="service in services" 
              :key="service.title"
              class="bg-white p-8 rounded-3xl border border-gray-100 hover:border-rose-200 hover:shadow-xl hover:-translate-y-1 transition-all group"
            >
              <div class="w-14 h-14 bg-rose-50 rounded-2xl flex items-center justify-center mb-6 group-hover:bg-rose-600 transition-colors">
                <UIcon :name="service.icon" class="w-7 h-7 text-rose-600 group-hover:text-white" />
              </div>
              <h4 class="text-xl font-bold text-gray-900 mb-3">{{ service.title }}</h4>
              <p class="text-gray-500 leading-relaxed">{{ service.description }}</p>
            </div>
          </div>

          <div class="mt-16 bg-white p-8 rounded-3xl border border-dashed border-rose-200 text-center">
            <p class="text-lg text-gray-700 font-medium italic">
              "Prices are very reasonable even for students. Highly Recommended!"
            </p>
            <div class="mt-6 flex justify-center">
              <UButton
                variant="link"
                color="rose"
                icon="i-lucide-arrow-right"
                trailing
                size="lg"
                @click="scrollTo('#reviews')"
              >
                Read more testimonials
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-6 mb-16">
            <div class="space-y-4">
              <h2 class="text-sm font-black text-rose-600 uppercase tracking-[0.2em]">Testimonials</h2>
              <h3 class="text-4xl font-bold text-gray-900">What Our Clients Say</h3>
            </div>
            <div class="flex items-center gap-4 bg-gray-50 px-6 py-4 rounded-2xl border border-gray-100">
              <div class="text-right">
                <p class="text-2xl font-black text-gray-900">{{ formatRating(business.review_rating) }}</p>
                <p class="text-xs font-bold text-gray-400 uppercase">Average Rating</p>
              </div>
              <div class="w-px h-10 bg-gray-200"></div>
              <div class="flex gap-1 text-rose-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star-filled" class="w-5 h-5" />
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in business.user_reviews" 
              :key="review.Name"
              class="bg-white p-8 rounded-3xl border border-gray-100 shadow-sm flex flex-col justify-between"
            >
              <div>
                <div class="flex gap-0.5 text-rose-500 mb-6">
                  <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star-filled" class="w-4 h-4" />
                </div>
                <p class="text-gray-700 italic leading-relaxed mb-8">"{{ review.Description }}"</p>
              </div>
              <div class="flex items-center gap-4 pt-6 border-t border-gray-50">
                <div class="w-12 h-12 rounded-full bg-rose-50 flex items-center justify-center text-rose-600 font-bold">
                  {{ review.Name.charAt(0) }}
                </div>
                <div>
                  <p class="font-bold text-gray-900">{{ review.Name }}</p>
                  <p class="text-xs text-gray-400">{{ review.When }}</p>
                </div>
              </div>
            </div>
          </div>

          <div class="mt-16 text-center">
            <UButton
              variant="outline"
              color="gray"
              size="xl"
              class="rounded-full px-12 border-2"
              :to="business.maps_link"
              target="_blank"
            >
              See All {{ business.review_count }} Google Reviews
            </UButton>
          </div>
        </div>
      </section>

      <!-- Hours & Contact Section -->
      <section class="py-24 bg-gray-900 text-white overflow-hidden relative">
        <div class="absolute top-0 right-0 w-1/2 h-full bg-rose-600/10 skew-x-12 translate-x-1/2"></div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-20">
            <div class="space-y-12">
              <div>
                <h2 class="text-sm font-black text-rose-400 uppercase tracking-[0.2em] mb-4">Availability</h2>
                <h3 class="text-4xl font-bold mb-8">We're Open 24/7</h3>
                
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div 
                    v-for="(hours, day) in business.open_hours" 
                    :key="day"
                    class="flex justify-between items-center py-3 border-b border-gray-800"
                  >
                    <span class="font-medium text-gray-400">{{ day }}</span>
                    <span class="font-bold text-rose-400">{{ hours[0] }}</span>
                  </div>
                </div>
              </div>

              <div class="bg-gray-800/50 p-8 rounded-3xl border border-gray-700">
                <h4 class="text-xl font-bold mb-6">Need a consultation?</h4>
                <div class="space-y-6">
                  <a :href="`tel:${business.phone}`" class="flex items-center gap-4 hover:text-rose-400 transition-colors group">
                    <div class="w-12 h-12 rounded-xl bg-gray-700 flex items-center justify-center group-hover:bg-rose-600">
                      <UIcon name="i-lucide-phone" class="w-6 h-6" />
                    </div>
                    <div>
                      <p class="text-xs text-gray-500 font-bold uppercase tracking-widest">Call Us</p>
                      <p class="text-lg font-bold">{{ business.phone }}</p>
                    </div>
                  </a>
                  <div class="flex items-center gap-4">
                    <div class="w-12 h-12 rounded-xl bg-gray-700 flex items-center justify-center">
                      <UIcon name="i-lucide-map-pin" class="w-6 h-6 text-rose-400" />
                    </div>
                    <div>
                      <p class="text-xs text-gray-500 font-bold uppercase tracking-widest">Visit Us</p>
                      <p class="text-lg font-bold">Meherban Colony, Islamabad</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div id="location" class="space-y-8">
              <h2 class="text-sm font-black text-rose-400 uppercase tracking-[0.2em]">Our Location</h2>
              <h3 class="text-4xl font-bold">Find Us in Islamabad</h3>
              <p class="text-gray-400 text-lg leading-relaxed">
                Located conveniently in Hostel City, Lane 10 Street 3, Meherban Colony Chatta Bakhtawar. 
                We are easily accessible for students and residents in the Islamabad area.
              </p>
              
              <div class="aspect-video w-full rounded-3xl overflow-hidden grayscale contrast-125 opacity-80 border border-gray-800 relative group">
                <img 
                  :src="business.thumbnail" 
                  alt="Location Preview" 
                  class="w-full h-full object-cover"
                />
                <div class="absolute inset-0 bg-gray-900/40 flex items-center justify-center">
                  <UButton
                    size="xl"
                    color="white"
                    variant="solid"
                    class="rounded-full px-8 py-3 text-gray-900 font-bold shadow-2xl"
                    :to="business.maps_link"
                    target="_blank"
                    icon="i-lucide-external-link"
                  >
                    Open Google Maps
                  </UButton>
                </div>
              </div>

              <p class="text-gray-500 italic flex items-center gap-2">
                <UIcon name="i-lucide-info" class="w-5 h-5 text-rose-400" />
                {{ business.address }}
              </p>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-gray-100 pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="w-8 h-8 bg-rose-600 rounded-full flex items-center justify-center text-white font-serif text-sm">M</div>
              <span class="text-xl font-bold tracking-tight">{{ business.title }}</span>
            </div>
            <p class="text-gray-500 leading-relaxed">
              Your professional beauty salon in Islamabad. Open 24/7 for all your beauty and styling needs at affordable prices.
            </p>
            <div class="flex gap-4">
              <UButton variant="ghost" color="gray" icon="i-lucide-facebook" class="rounded-full" />
              <UButton variant="ghost" color="gray" icon="i-lucide-instagram" class="rounded-full" />
            </div>
          </div>

          <div>
            <h4 class="font-bold text-gray-900 mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.name">
                <a :href="link.href" @click.prevent="scrollTo(link.href)" class="text-gray-500 hover:text-rose-600 transition-colors">
                  {{ link.name }}
                </a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-gray-900 mb-6">Our Services</h4>
            <ul class="space-y-4">
              <li v-for="service in services" :key="service.title" class="text-gray-500">
                {{ service.title }}
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-gray-900 mb-6">Contact Info</h4>
            <ul class="space-y-4 text-gray-500">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-rose-500 shrink-0 mt-0.5" />
                <span>{{ business.address }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="w-5 h-5 text-rose-500 shrink-0" />
                <span>{{ business.phone }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="w-5 h-5 text-rose-500 shrink-0" />
                <span>Open 24/7</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-gray-50 flex flex-col md:flex-row justify-between items-center gap-4 text-sm text-gray-400">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <div class="flex gap-8">
            <a href="#" class="hover:text-gray-900 transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-gray-900 transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
@import "tailwindcss";
@import "@nuxt/ui";

@theme {
  --color-rose-50: #fff1f2;
  --color-rose-100: #ffe4e6;
  --color-rose-200: #fecdd3;
  --color-rose-400: #fb7185;
  --color-rose-500: #f43f5e;
  --color-rose-600: #e11d48;
  --color-rose-700: #be123c;
  --color-rose-900: #881337;
}

html {
  scroll-behavior: smooth;
}

.font-serif {
  font-family: ui-serif, Georgia, Cambria, "Times New Roman", Times, serif;
}
</style>
