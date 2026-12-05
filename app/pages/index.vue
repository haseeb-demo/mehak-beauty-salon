<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg, defineWebPage, defineWebSite } from '#imports'

/**
 * MEHAK BEAUTY SALON - Landing Page
 * Created with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// Data source from runtime API
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive data normalization
const b = computed(() => {
  const data = live.value || {}
  
  const clean = (val: any) => typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
  const isValid = (val: any) => val && val !== 'N/A' && val !== ''
  
  return {
    title: clean(data.title) || 'Mehak Beauty Salon',
    category: clean(data.category) || 'Beauty Salon',
    description: clean(data.description),
    phone: clean(data.phone),
    address: clean(data.address),
    city: clean(data.complete_address?.city) || 'Islamabad',
    street: clean(data.complete_address?.street),
    postalCode: clean(data.complete_address?.postal_code),
    country: clean(data.complete_address?.country) || 'PK',
    lat: Number.isFinite(Number(data.latitude)) ? Number(data.latitude) : null,
    lng: Number.isFinite(Number(data.longitude || data.longtitude)) ? Number(data.longitude || data.longtitude) : null,
    rating: Number(data.review_rating) || 0,
    reviewCount: Number(data.review_count) || 0,
    thumbnail: data.thumbnail || '',
    images: Array.isArray(data.images) ? data.images.filter(img => typeof img === 'string' && img.startsWith('http')) : [],
    reviews: Array.isArray(data.user_reviews) ? data.user_reviews.map(r => ({
      id: r.review_id,
      name: clean(r.Name) || 'Guest',
      rating: Number(r.Rating) || 5,
      text: clean(r.text_original || r.Description),
      avatar: r.ProfilePicture || '',
      date: r.published_at || r.When || ''
    })).filter(r => r.text.length > 5).slice(0, 6) : [],
    hours: data.open_hours || null,
    timezone: data.timezone || 'Asia/Karachi',
    links: {
      maps: data.link || '',
      website: data.web_site || ''
    }
  }
})

// SEO & Metadata
const pageTitle = computed(() => `${b.value.title} | Premium ${b.value.category} in ${b.value.city}`)
const pageDesc = computed(() => {
  if (b.value.description) return b.value.description
  return `Experience premium beauty services at ${b.value.title}. Specializing in whitening facials, expert hair coloring, and personalized pampering in ${b.value.city}. Open 24/7.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: pageTitle,
  ogTitle: pageTitle,
  description: pageDesc,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image Declarations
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

// Schema.org Structured Data
useSchemaOrg([
  defineWebSite({
    name: b.value.title
  }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'HealthAndBeautyBusiness',
    name: b.value.title,
    address: {
      streetAddress: b.value.street,
      addressLocality: b.value.city,
      postalCode: b.value.postalCode,
      addressCountry: b.value.country
    },
    geo: b.value.lat ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    ratingValue: b.value.rating,
    reviewCount: b.value.reviewCount,
    priceRange: '$$',
    image: b.value.thumbnail
  })
])

// Mobile Menu State
const isMenuOpen = ref(false)
const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value
const closeMenu = () => isMenuOpen.value = false

// Form Logic
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

const handleContact = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  // Basic validation
  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill in all required fields.'
    return
  }

  formStatus.value = 'sending'

  // Prepare Mailto
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value.phone ? '' : 'contact@example.com'}?subject=${subject}&body=${body}`
  
  // Note: We use a placeholder if no email exists in data, though b.value.phone is used for context
  // Using a generic destination or the business name if email is missing
  window.location.href = mailtoUrl

  setTimeout(() => {
    formStatus.value = 'success'
    formMessage.value = 'Your email application should have opened. If it did not, please contact us directly.'
  }, 500)
}

// Mounted state for client-only logic (Today's hours)
const isMounted = ref(false)
const todayDay = ref('')
onMounted(() => {
  isMounted.value = true
  todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeMenu()
  })
})

const currentYear = new Date().getFullYear()

// Map Logic
const googleMapsEmbedUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_IF_NEEDED&q=${b.value.lat},${b.value.lng}`
  }
  if (b.value.address) {
    return `https://www.google.com/maps?q=${encodeURIComponent(b.value.address)}&output=embed`
  }
  return null
})

const directionsUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.lat},${b.value.lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address || b.value.title)}`
})

// Gallery merging
const galleryImages = computed(() => {
  const imgs = [...b.value.images]
  if (b.value.thumbnail && !imgs.includes(b.value.thumbnail)) {
    imgs.unshift(b.value.thumbnail)
  }
  return imgs.slice(0, 9)
})

// Computed Services (derived from reviews/archetype)
const services = [
  { name: 'Whitening Facials', desc: 'Deeply relaxing treatments for glowing, fresh skin.', icon: 'i-lucide-sparkles' },
  { name: 'Expert Hair Color', desc: 'Professional coloring options tailored to your style.', icon: 'i-lucide-scissors' },
  { name: 'Bridal & Party Makeup', desc: 'Stunning looks for your most special occasions.', icon: 'i-lucide-heart' },
  { name: 'Skin Care Pampering', desc: 'Personalized treatments that make you feel at home.', icon: 'i-lucide-smile' }
]
</script>

<template>
  <div 
    class="min-h-dvh font-sans text-slate-900 bg-white selection:bg-rose-100 selection:text-rose-900"
    style="--brand: #db2777; --brand-dark: #be185d; --brand-soft: #fdf2f8; --brand-ink: #9d174d;"
  >
    <!-- Skip to Content -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:rounded-md focus:outline-rose-600">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">
            {{ b.title }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" 
             :key="link" 
             :href="`#${link.toLowerCase()}`"
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link }}
          </a>
          <UButton 
            v-if="b.phone"
            :to="`tel:${b.phone}`"
            size="lg"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full shadow-sm"
          >
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMenu"
          class="md:hidden p-2 text-slate-600 hover:text-rose-600 outline-none"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div 
          v-if="isMenuOpen" 
          id="mobile-menu"
          class="absolute top-20 inset-x-0 bg-white border-b border-slate-100 shadow-xl md:hidden"
        >
          <div class="px-4 py-6 space-y-4">
            <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" 
               :key="link" 
               :href="`#${link.toLowerCase()}`"
               @click="closeMenu"
               class="block text-lg font-medium text-slate-700">
              {{ link }}
            </a>
            <UButton 
              v-if="b.phone"
              :to="`tel:${b.phone}`"
              block
              size="xl"
              class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-xl"
            >
              Call {{ b.phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 md:pt-24 md:pb-32 bg-linear-to-b from-(--brand-soft) to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-2 gap-12 items-center">
            <div class="space-y-8 animate-in fade-in slide-in-from-left-4 duration-700">
              <div class="space-y-4">
                <UBadge 
                  variant="subtle" 
                  class="bg-rose-100 text-rose-700 px-3 py-1 rounded-full font-semibold uppercase tracking-wider text-xs"
                >
                  {{ b.category }} • {{ b.city }}
                </UBadge>
                <h1 class="text-4xl lg:text-6xl font-bold text-slate-900 leading-tight text-balance">
                  {{ b.title }}
                </h1>
                <p class="text-lg lg:text-xl text-slate-600 text-pretty max-w-lg">
                  Where beauty meets personalized care. Experience expert whitening facials, hair styling, and professional pampering in a clean, expert environment.
                </p>
              </div>

              <div class="flex flex-col sm:flex-row gap-4">
                <UButton 
                  v-if="b.phone"
                  :to="`tel:${b.phone}`"
                  size="xl"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 rounded-full shadow-lg h-14"
                >
                  Book Your Visit
                </UButton>
                <UButton 
                  v-if="b.address"
                  :to="directionsUrl"
                  target="_blank"
                  variant="outline"
                  size="xl"
                  class="border-slate-200 text-slate-700 px-8 rounded-full h-14 bg-white hover:bg-slate-50"
                >
                  Get Directions
                </UButton>
              </div>

              <div v-if="b.reviewCount > 0" class="flex items-center gap-4 pt-4">
                <div class="flex gap-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                         class="size-5" :class="i <= Math.round(b.rating) ? 'text-amber-400 fill-amber-400' : 'text-slate-200'" />
                </div>
                <p class="text-sm text-slate-500 font-medium">
                  <span class="text-slate-900">{{ b.rating }} Rating</span> from {{ b.reviewCount }} local clients
                </p>
              </div>
            </div>

            <div class="relative group">
              <div class="absolute -inset-4 bg-rose-200/50 rounded-3xl blur-2xl group-hover:bg-rose-300/50 transition-colors duration-500"></div>
              <div class="relative aspect-4/5 md:aspect-square rounded-2xl overflow-hidden shadow-2xl border-4 border-white">
                <img 
                  v-if="b.thumbnail"
                  :src="b.thumbnail" 
                  :alt="b.title"
                  class="size-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.style.display = 'none'"
                />
                <div v-else class="size-full bg-slate-100 flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="size-20 text-slate-200" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 border-y border-slate-100 bg-slate-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center space-y-2">
              <UIcon name="i-lucide-clock" class="size-8 text-(--brand-ink) mx-auto" />
              <p class="text-sm font-bold text-slate-900">Always Open</p>
              <p class="text-xs text-slate-500">24/7 Professional Service</p>
            </div>
            <div class="text-center space-y-2">
              <UIcon name="i-lucide-map-pin" class="size-8 text-(--brand-ink) mx-auto" />
              <p class="text-sm font-bold text-slate-900">Premium Location</p>
              <p class="text-xs text-slate-500">{{ b.city }}, Islamabad</p>
            </div>
            <div class="text-center space-y-2">
              <UIcon name="i-lucide-shield-check" class="size-8 text-(--brand-ink) mx-auto" />
              <p class="text-sm font-bold text-slate-900">Highly Trusted</p>
              <p class="text-xs text-slate-500">{{ b.rating }} Overall Rating</p>
            </div>
            <div class="text-center space-y-2">
              <UIcon name="i-lucide-banknote" class="size-8 text-(--brand-ink) mx-auto" />
              <p class="text-sm font-bold text-slate-900">Reasonable Prices</p>
              <p class="text-xs text-slate-500">Student Friendly Services</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1 space-y-6">
              <h2 class="text-3xl font-bold text-slate-900">Your Home for Radiance & Care</h2>
              <p class="text-lg text-slate-600 leading-relaxed">
                Located in the heart of Islamabad, <strong>{{ b.title }}</strong> is dedicated to providing high-quality beauty treatments with a personalized touch. Our clients often highlight the friendly atmosphere and the expert guidance provided by our super-talented staff. 
              </p>
              <p class="text-lg text-slate-600 leading-relaxed">
                Whether you're looking for a relaxing whitening facial that leaves your skin smooth and glowing or a professional hair color transformation, we ensure every visit feels like home.
              </p>
              <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div v-for="item in ['Expert Staff', 'Clean Environment', 'Professional Products', 'Comfortable Space']" 
                     :key="item" class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-500 shrink-0" />
                  <span class="text-slate-700 font-medium">{{ item }}</span>
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="bg-rose-50 aspect-square rounded-2xl"></div>
                  <div class="bg-slate-100 aspect-3/4 rounded-2xl"></div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="bg-slate-100 aspect-3/4 rounded-2xl"></div>
                  <div class="bg-rose-50 aspect-square rounded-2xl"></div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-3xl font-bold text-slate-900">Our Premium Services</h2>
            <p class="text-slate-600 max-w-2xl mx-auto">
              Professional beauty care tailored to your specific needs, using only the best products and techniques.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.name" 
                 class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow group">
              <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-6 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.name }}</h3>
              <p class="text-slate-600 text-sm leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-3xl font-bold text-slate-900">In the Salon</h2>
            <p class="text-slate-600">A glimpse into our world and the results we deliver.</p>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 lg:gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
                 class="relative aspect-square overflow-hidden rounded-xl bg-slate-100 group">
              <img 
                :src="img" 
                alt="Salon Interior" 
                class="size-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="space-y-4">
              <h2 class="text-3xl font-bold text-slate-900">What Our Clients Say</h2>
              <p class="text-slate-600">Verified reviews from our valued customers.</p>
            </div>
            <div v-if="b.reviewCount > 0" class="bg-white p-4 rounded-xl shadow-sm border border-slate-100 flex items-center gap-4">
              <div class="text-3xl font-bold text-amber-500">{{ b.rating }}</div>
              <div class="space-y-1">
                <div class="flex gap-0.5">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                         class="size-4" :class="i <= Math.round(b.rating) ? 'text-amber-400 fill-amber-400' : 'text-slate-200'" />
                </div>
                <p class="text-xs font-medium text-slate-500">Based on {{ b.reviewCount }} Reviews</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews" :key="review.id" 
                 class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.avatar" 
                  :alt="review.name" 
                  size="md"
                  class="ring-2 ring-rose-50"
                />
                <div>
                  <p class="font-bold text-slate-900">{{ review.name }}</p>
                  <div class="flex gap-0.5">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                           class="size-3" :class="i <= review.rating ? 'text-amber-400 fill-amber-400' : 'text-slate-200'" />
                  </div>
                </div>
              </div>
              <blockquote class="text-slate-600 italic leading-relaxed flex-grow">
                "{{ review.text }}"
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Contact Info -->
            <div class="space-y-12">
              <div class="space-y-4">
                <h2 class="text-3xl font-bold text-slate-900">Get in Touch</h2>
                <p class="text-slate-600 text-lg">
                  Have questions or want to book an appointment? We're available 24/7 to assist you.
                </p>
              </div>

              <div class="space-y-6">
                <div v-if="b.phone" class="flex gap-4">
                  <div class="size-12 rounded-xl bg-rose-50 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-900 mb-1">Phone</p>
                    <a :href="`tel:${b.phone}`" class="text-slate-600 hover:text-(--brand-ink) transition-colors">
                      {{ b.phone }}
                    </a>
                  </div>
                </div>

                <div v-if="b.address" class="flex gap-4">
                  <div class="size-12 rounded-xl bg-rose-50 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-900 mb-1">Location</p>
                    <p class="text-slate-600 leading-relaxed max-w-xs">
                      {{ b.address }}
                    </p>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="size-12 rounded-xl bg-rose-50 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-900 mb-1">Opening Hours</p>
                    <p class="text-slate-600">Open 24 Hours, 7 Days a Week</p>
                  </div>
                </div>
              </div>

              <!-- Mini Map Fallback / Embed -->
              <div v-if="googleMapsEmbedUrl" class="aspect-video rounded-2xl overflow-hidden shadow-inner border border-slate-100 bg-slate-50">
                <iframe
                  width="100%"
                  height="100%"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="googleMapsEmbedUrl"
                ></iframe>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white p-8 md:p-10 rounded-3xl border border-slate-100 shadow-xl">
              <form @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden">
                  <label for="website">Website</label>
                  <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-2">
                  <label for="name" class="block text-sm font-bold text-slate-900">Your Name *</label>
                  <input 
                    id="name"
                    v-model="form.name"
                    type="text"
                    required
                    maxlength="100"
                    placeholder="Enter your full name"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-rose-50 outline-hidden transition-all"
                  />
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-bold text-slate-900">Email Address *</label>
                    <input 
                      id="email"
                      v-model="form.email"
                      type="email"
                      required
                      maxlength="254"
                      placeholder="email@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-rose-50 outline-hidden transition-all"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-bold text-slate-900">Phone Number</label>
                    <input 
                      id="phone"
                      v-model="form.phone"
                      type="tel"
                      maxlength="30"
                      placeholder="Optional"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-rose-50 outline-hidden transition-all"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-bold text-slate-900">How can we help? *</label>
                  <textarea 
                    id="message"
                    v-model="form.message"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Tell us what service you're interested in..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-(--brand) focus:ring-4 focus:ring-rose-50 outline-hidden transition-all resize-none"
                  ></textarea>
                </div>

                <div class="pt-2">
                  <UButton 
                    type="submit"
                    block
                    size="xl"
                    :loading="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl h-14"
                  >
                    Open Email Application
                  </UButton>
                  <p class="mt-4 text-xs text-center text-slate-400">
                    This form will open your email application with the message ready to send.
                  </p>
                </div>

                <Transition
                  enter-active-class="transition duration-300 ease-out"
                  enter-from-class="opacity-0 translate-y-2"
                  enter-to-class="opacity-100 translate-y-0"
                >
                  <div 
                    v-if="formMessage" 
                    :class="formStatus === 'error' ? 'bg-red-50 text-red-700 border-red-100' : 'bg-emerald-50 text-emerald-700 border-emerald-100'"
                    class="p-4 rounded-xl border text-sm text-center"
                    role="alert"
                    aria-live="polite"
                  >
                    {{ formMessage }}
                  </div>
                </Transition>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-300 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          <div class="space-y-6">
            <h3 class="text-white text-xl font-bold tracking-tight">{{ b.title }}</h3>
            <p class="text-sm leading-relaxed text-slate-400">
              Premium beauty care and professional salon services in Islamabad. Open 24/7 for your convenience.
            </p>
            <div class="flex gap-4">
              <UButton 
                v-if="b.phone"
                :to="`tel:${b.phone}`"
                variant="ghost"
                icon="i-lucide-phone"
                class="text-white hover:bg-white/10"
                aria-label="Call us"
              />
              <UButton 
                v-if="b.address"
                :to="directionsUrl"
                target="_blank"
                variant="ghost"
                icon="i-lucide-map-pin"
                class="text-white hover:bg-white/10"
                aria-label="Directions"
              />
            </div>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link">
                <a :href="`#${link.toLowerCase()}`" class="hover:text-white transition-colors">{{ link }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Hours</h4>
            <ul class="space-y-2 text-sm">
              <li class="flex justify-between">
                <span>Everyday</span>
                <span class="text-white font-medium">Open 24/7</span>
              </li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-bold mb-6">Visit Us</h4>
            <p v-if="b.address" class="text-sm leading-relaxed">
              {{ b.address }}
            </p>
            <UButton 
              v-if="b.address"
              :to="directionsUrl"
              target="_blank"
              variant="outline"
              block
              class="border-slate-700 text-white hover:bg-slate-800"
            >
              Open in Maps
            </UButton>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between gap-4 text-xs text-slate-500">
          <p>© {{ currentYear }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-8">
            <span v-if="b.reviewCount > 0">{{ b.rating }} Stars on Google Maps</span>
            <span v-if="b.phone">{{ b.phone }}</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom,16px)] flex gap-4">
      <UButton 
        v-if="b.phone"
        :to="`tel:${b.phone}`"
        size="xl"
        block
        class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-xl"
      >
        <UIcon name="i-lucide-phone" class="mr-2" />
        Call
      </UButton>
      <UButton 
        v-if="b.address"
        :to="directionsUrl"
        target="_blank"
        size="xl"
        block
        class="flex-1 bg-slate-900 hover:bg-black text-white font-bold rounded-xl"
      >
        <UIcon name="i-lucide-navigation" class="mr-2" />
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Standard CSS variables for brand colors are handled in :style or top-level wrapper */
:root {
  scroll-behavior: smooth;
}

@keyframes slide-up {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-slide-up {
  animation: slide-up 0.6s ease-out forwards;
}
</style>
