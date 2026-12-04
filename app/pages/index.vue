<script setup lang="ts">
definePageMeta({
  colorMode: 'light',
})

const business = {
  title: "MEHAK BEAUTY SALON",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Hostel city, Lane 10 Street 3, Meherban Colony Chatta Bakhtawar, Islamabad, 44000, Pakistan",
  complete_address: {
    borough: "Meherban Colony Chatta Bakhtawar",
    street: "Hostel city, Lane 10 Street 3",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  phone: "+92 318 5199560",
  latitude: 33.6575118,
  longitude: 73.1566957,
  review_count: 112,
  review_rating: 4.8,
  reviews_per_rating: {
    "1": 3,
    "2": 0,
    "3": 0,
    "4": 5,
    "5": 104
  },
  open_hours: {
    "Friday": ["Open 24 hours"],
    "Monday": ["Open 24 hours"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["Open 24 hours"],
    "Thursday": ["Open 24 hours"],
    "Tuesday": ["Open 24 hours"],
    "Wednesday": ["Open 24 hours"]
  },
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLe2rcPPqgyA1O8f0ueHJCGtLLULW2fpbjsiHY4qV_dGiKXeI-SBtjO0deEMQP9tHOBIFKzUbL4-lbms7X7v7bgr7KraTvrlUqSfpugEotO37rxrgcT-RHyt8ciz2eHE13xpEc6e8yThjCh6=w1200-k-no",
  user_reviews: [
    {
      Name: "Alishba Rafique",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXsJvuicZupOilaoYCE2Wst9LU37yTZR44r6Z1A9skLRDZBNU3NqA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a wonderful experience with the whitening facial! My skin feels so fresh, smooth, and glowing. The treatment was very relaxing, and I absolutely loved the results. Highly satisfied with the service and would definitely recommend it to everyone ❤️✨",
      published_at: "2026-11-18T16:40:48.238793Z"
    },
    {
      Name: "Pure soul 5670",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjW79EPEy5AkdYtw5KK08pTf1lYNBiUWOjgtpa8aHkAYbaieEho=s120-c-rp-mo-br100",
      Rating: 4,
      Description: "Amazing experience specially the efforts made by super talented and all rounder staff....satisfied with the services specially the way you ve guided and provided me options for hair color Mx plus the way you n your staff treat customers is truely amazing.....very good experience",
      published_at: "2026-10-24T14:24:17.538487Z"
    },
    {
      Name: "Faryal Masood",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIXcOFAn26KCvlLQWKYtUf2fTd0v1eDQjRLjVlRjNrxDx0ZfA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "The staff was very friendly and expert. The final look was just perfect and the environment was very clean and comfortable. Best thing is their prices are very reasonable even for students. Highly Recommended! 5/5",
      published_at: "2026-10-06T11:45:18.600921Z"
    },
    {
      Name: "Wasna Masood",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIe2mYf9s9z-mbKMV9B7Qg2zsKxjHRCe-x11FVtZkxd0Kl7Xg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Amazing service at very reasonable prices! The work is excellent and the owner is such a sweet and cooperative person. Loved it\nHighly recommended",
      published_at: "2026-10-28T19:26:53.594116Z"
    },
    {
      Name: "Saiqa Abbasi",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJFJLou1BnK-LPJ8XN4Qcsj1rpTmhr27iJTbmsjWS3Vk4xVYg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Amazing service quality. The best thing about them is the personalized touch they give to every customer and guide you so well. Mehak beauty salon always feels like home where i can go and get all the pampering done.\nRawalpindi",
      published_at: "2026-09-14T11:26:45.20379Z"
    }
  ]
}

const brandStyles = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}

const isMenuOpen = ref(false)
const mounted = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  mounted.value = true
  try {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
  } catch {
    todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

const phoneLink = computed(() => `tel:${business.phone.replace(/[^0-9+]/g, '')}`)
const mapsUrl = computed(() => `https://www.google.com/maps/place/MEHAK+BEAUTY+SALON/@${business.latitude},${business.longitude},17z`)
const directionsUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`)

const displayAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code
  ]
  return parts.filter(Boolean).join(', ')
})

const formatDate = (iso: string) => {
  return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(new Date(iso))
}

const expandedReviews = ref<Record<number, boolean>>({})
const toggleReview = (idx: number) => {
  expandedReviews.value[idx] = !expandedReviews.value[idx]
}

useSeoMeta({
  title: `${business.title} | Beauty Salon in Islamabad`,
  description: `Professional beauty services in Meherban Colony, Islamabad. Highly rated whitening facials, hair coloring, and expert makeup with ${business.review_rating} stars from ${business.review_count} reviews.`,
  ogTitle: `${business.title} | Professional Beauty Salon`,
  ogDescription: `Visit Mehak Beauty Salon in Islamabad for fresh skin, expert hair color, and reasonable prices. Highly recommended by 100+ satisfied clients.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

const navLinks = [
  { label: 'Home', to: '#home' },
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Contact', to: '#contact' }
]
</script>

<template>
  <div :style="brandStyles" class="font-sans text-gray-900 bg-white selection:bg-rose-100 selection:text-(--brand-ink)">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-60 focus:bg-white focus:px-4 focus:py-2 focus:rounded-md focus:shadow-lg focus:ring-2 focus:ring-(--brand)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <a href="#home" class="text-xl font-serif font-bold tracking-tight text-(--brand-ink)">
          {{ business.title }}
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-gray-600 hover:text-(--brand) transition-colors">
            {{ link.label }}
          </a>
          <a :href="phoneLink" class="inline-flex items-center justify-center px-4 py-2 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-full transition-all shadow-sm active:scale-95">
            Call Now
          </a>
        </nav>

        <!-- Mobile Toggle -->
        <button 
          class="md:hidden p-2 text-gray-600 hover:text-(--brand) focus-visible:ring-2 focus-visible:ring-(--brand) rounded-lg"
          @click="isMenuOpen = !isMenuOpen"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-16 inset-x-0 bg-white border-b border-gray-100 shadow-xl overflow-hidden">
          <div class="px-4 py-6 space-y-4">
            <a v-for="link in navLinks" :key="link.to" :href="link.to" @click="isMenuOpen = false" class="block text-lg font-medium text-gray-900">
              {{ link.label }}
            </a>
            <a :href="phoneLink" class="block w-full py-3 text-center font-bold text-white bg-(--brand) rounded-xl">
              Call {{ business.phone }}
            </a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section id="home" class="relative pt-12 pb-20 lg:pt-24 lg:pb-32 overflow-hidden scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 lg:items-center">
            <div class="max-w-2xl">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider mb-6">
                <UIcon name="i-lucide-star" class="size-3 fill-current" />
                {{ business.review_rating }} Rating · {{ business.review_count }} Client Reviews
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-black text-gray-900 leading-tight mb-6">
                Beauty Care That <br />
                <span class="text-(--brand)">Makes You Glow.</span>
              </h1>
              <p class="text-lg text-gray-600 mb-10 leading-relaxed max-w-xl">
                Experience expert whitening facials, professional hair styling, and personalized pampering in the heart of Islamabad. Dedicated to bringing out your best look with expert care.
              </p>
              <div class="flex flex-col sm:flex-row gap-4">
                <a :href="phoneLink" class="inline-flex items-center justify-center px-8 py-4 text-base font-bold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-2xl shadow-lg hover:shadow-xl transition-all active:scale-95 group">
                  Book Your Appointment
                  <UIcon name="i-lucide-arrow-right" class="ml-2 size-5 transition-transform group-hover:translate-x-1" />
                </a>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-8 py-4 text-base font-bold text-gray-700 bg-gray-50 hover:bg-gray-100 rounded-2xl transition-all active:scale-95">
                  Get Directions
                </a>
              </div>
            </div>

            <div class="relative">
              <div class="relative z-10 rounded-[2rem] overflow-hidden shadow-2xl bg-gray-200 aspect-4/3 lg:aspect-square">
                <img 
                  :src="business.thumbnail" 
                  :alt="business.title"
                  class="size-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                />
              </div>
              <!-- Decorative elements -->
              <div class="absolute -top-6 -right-6 size-32 bg-(--brand-soft) rounded-full -z-0 blur-2xl opacity-50"></div>
              <div class="absolute -bottom-10 -left-10 size-64 bg-rose-100 rounded-full -z-0 blur-3xl opacity-30"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-gray-50 py-8 border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center lg:text-left">
              <p class="text-2xl font-serif font-bold text-gray-900">{{ business.review_rating }} / 5</p>
              <p class="text-sm text-gray-500">Google Rating</p>
            </div>
            <div class="text-center lg:text-left">
              <p class="text-2xl font-serif font-bold text-gray-900">24 / 7</p>
              <p class="text-sm text-gray-500">Always Open</p>
            </div>
            <div class="text-center lg:text-left">
              <p class="text-2xl font-serif font-bold text-gray-900">110+</p>
              <p class="text-sm text-gray-500">Happy Clients</p>
            </div>
            <div class="text-center lg:text-left">
              <p class="text-2xl font-serif font-bold text-gray-900">Islamabad</p>
              <p class="text-sm text-gray-500">Meherban Colony</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <div class="grid grid-cols-2 gap-4">
                <div class="aspect-square bg-rose-50 rounded-3xl flex items-center justify-center p-8 text-center border border-rose-100">
                  <p class="text-(--brand-ink) font-serif font-bold italic">"Feels like home"</p>
                </div>
                <div class="aspect-square bg-gray-50 rounded-3xl flex items-center justify-center p-8 text-center border border-gray-100 translate-y-8">
                  <p class="text-gray-600 font-serif font-bold italic">"Friendly & Expert Staff"</p>
                </div>
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 mb-8 leading-tight">
                Where Excellence <br />
                Meets Personal Care
              </h2>
              <div class="space-y-6 text-gray-600 leading-relaxed">
                <p>
                  At Mehak Beauty Salon, we pride ourselves on providing a clean, comfortable, and personalized experience for every client. Whether you're a student looking for reasonable pricing or seeking professional whitening treatments and hair color guidance, our super talented staff is here to help.
                </p>
                <p>
                  We are known for our cooperative and friendly environment, making every visit a relaxing escape. Clients describe our space as a "personalized touch" that guides you toward your best look.
                </p>
              </div>
              <ul class="mt-8 space-y-4">
                <li class="flex items-center gap-3 text-gray-700">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand)" />
                  Reasonable prices for students
                </li>
                <li class="flex items-center gap-3 text-gray-700">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand)" />
                  Clean and comfortable environment
                </li>
                <li class="flex items-center gap-3 text-gray-700">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand)" />
                  Personalized beauty guidance
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 lg:py-32 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900 mb-4">Our Professional Services</h2>
            <p class="text-gray-600">Expert treatments designed for your skin and hair needs, mentioned by our satisfied guests.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Facial -->
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow">
              <div class="size-14 bg-rose-50 rounded-2xl flex items-center justify-center text-(--brand) mb-6">
                <UIcon name="i-lucide-sparkles" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-3">Whitening Facial</h3>
              <p class="text-gray-600 leading-relaxed">Highly rated by our clients for smooth, fresh, and glowing results. A relaxing treatment with excellent results.</p>
            </div>
            <!-- Hair -->
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow">
              <div class="size-14 bg-blue-50 rounded-2xl flex items-center justify-center text-blue-600 mb-6">
                <UIcon name="i-lucide-scissors" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-3">Hair Coloring</h3>
              <p class="text-gray-600 leading-relaxed">Our super talented staff provides professional hair color options and guidance tailored to your preference.</p>
            </div>
            <!-- Makeup -->
            <div class="bg-white p-8 rounded-3xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow">
              <div class="size-14 bg-amber-50 rounded-2xl flex items-center justify-center text-amber-600 mb-6">
                <UIcon name="i-lucide-brush" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-gray-900 mb-3">Full Makeovers</h3>
              <p class="text-gray-600 leading-relaxed">Professional makeup services for that "perfect final look" in a clean and experts-led environment.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:flex items-start gap-16">
            <!-- Sidebar: Rating Summary -->
            <div class="lg:w-1/3 mb-12 lg:mb-0">
              <h2 class="text-3xl font-serif font-bold text-gray-900 mb-6">Selected Reviews</h2>
              <div class="flex items-center gap-4 mb-6">
                <span class="text-5xl font-black text-gray-900">{{ business.review_rating }}</span>
                <div>
                  <div class="flex text-amber-400 mb-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" :class="i > 4 ? 'opacity-20' : ''" />
                  </div>
                  <p class="text-sm text-gray-500">{{ business.review_count }} total Google reviews</p>
                </div>
              </div>

              <div class="space-y-3">
                <div v-for="rating in ['5', '4', '3', '2', '1']" :key="rating" class="flex items-center gap-3">
                  <span class="text-xs font-bold text-gray-500 w-3">{{ rating }}</span>
                  <div class="flex-1 h-2 bg-gray-100 rounded-full overflow-hidden">
                    <div 
                      class="h-full bg-amber-400 rounded-full" 
                      :style="{ width: (Number(business.reviews_per_rating[rating as keyof typeof business.reviews_per_rating]) / business.review_count * 100) + '%' }"
                    ></div>
                  </div>
                </div>
              </div>

              <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="mt-8 inline-flex items-center text-sm font-bold text-(--brand-ink) hover:underline">
                Read all reviews on Google
                <UIcon name="i-lucide-external-link" class="ml-1 size-4" />
              </a>
            </div>

            <!-- Review Grid -->
            <div class="lg:w-2/3 grid sm:grid-cols-2 gap-6">
              <div v-for="(review, idx) in business.user_reviews" :key="idx" class="bg-white p-6 rounded-2xl border border-gray-100 shadow-xs flex flex-col">
                <div class="flex items-center gap-3 mb-4">
                  <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="sm" class="bg-gray-100" />
                  <div class="min-w-0">
                    <p class="text-sm font-bold text-gray-900 truncate">{{ review.Name }}</p>
                    <p class="text-xs text-gray-500">{{ formatDate(review.published_at) }}</p>
                  </div>
                </div>
                <div class="flex text-amber-400 mb-3">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 fill-current" :class="i > review.Rating ? 'opacity-20' : ''" />
                </div>
                <p class="text-sm text-gray-600 leading-relaxed whitespace-pre-line" :class="expandedReviews[idx] ? '' : 'line-clamp-4'">
                  {{ review.Description }}
                </p>
                <button 
                  v-if="review.Description.length > 160" 
                  @click="toggleReview(idx)"
                  class="mt-auto pt-4 text-xs font-bold text-(--brand-ink) hover:text-(--brand) text-left"
                >
                  {{ expandedReviews[idx] ? 'Read less' : 'Read more' }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="contact" class="py-20 lg:py-32 bg-gray-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl font-serif font-bold text-gray-900 mb-8">Visit Us</h2>
              <div class="space-y-8">
                <div class="flex gap-4">
                  <div class="shrink-0 size-10 rounded-full bg-white flex items-center justify-center text-(--brand) shadow-sm">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="font-bold text-gray-900 mb-1">Our Location</p>
                    <p class="text-gray-600 text-sm leading-relaxed max-w-sm">{{ displayAddress }}</p>
                    <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center mt-2 text-sm font-bold text-(--brand-ink) hover:underline">
                      Get Directions
                      <UIcon name="i-lucide-arrow-right" class="ml-1 size-4" />
                    </a>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="shrink-0 size-10 rounded-full bg-white flex items-center justify-center text-(--brand) shadow-sm">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="font-bold text-gray-900 mb-1">Call Us</p>
                    <p class="text-gray-600 text-sm mb-1">Available 24/7 for appointments</p>
                    <a :href="phoneLink" class="text-lg font-black text-gray-900 hover:text-(--brand) transition-colors">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="shrink-0 size-10 rounded-full bg-white flex items-center justify-center text-(--brand) shadow-sm">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div class="flex-1">
                    <p class="font-bold text-gray-900 mb-4">Opening Hours</p>
                    <div class="space-y-2 max-w-xs">
                      <div v-for="(hours, day) in business.open_hours" :key="day" 
                           class="flex justify-between text-sm py-1 border-b border-gray-100 last:border-0"
                           :class="todayDay === day ? 'text-(--brand-ink) font-bold' : 'text-gray-600'"
                      >
                        <span>{{ day }}</span>
                        <span>{{ hours[0] }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="h-[400px] lg:h-full min-h-[400px] rounded-[2rem] overflow-hidden shadow-xl border-4 border-white">
              <iframe 
                :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&z=16&output=embed`"
                class="size-full border-0"
                loading="lazy"
                title="Map showing Mehak Beauty Salon"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white pt-16 pb-8">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 lg:col-span-2">
            <a href="#home" class="text-2xl font-serif font-bold text-white mb-6 block">
              {{ business.title }}
            </a>
            <p class="text-gray-400 text-sm leading-relaxed max-w-sm mb-8">
              Expert beauty treatments and personalized care in Islamabad. Known for whitening facials, hair color, and friendly service at reasonable prices.
            </p>
          </div>
          <div>
            <p class="text-sm font-bold uppercase tracking-widest text-gray-500 mb-6">Navigation</p>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-sm text-gray-300 hover:text-white transition-colors">
                  {{ link.label }}
                </a>
              </li>
            </ul>
          </div>
          <div>
            <p class="text-sm font-bold uppercase tracking-widest text-gray-500 mb-6">Location</p>
            <p class="text-sm text-gray-300 leading-relaxed mb-4">
              {{ displayAddress }}
            </p>
            <a :href="phoneLink" class="text-sm font-bold text-rose-400">
              {{ business.phone }}
            </a>
          </div>
        </div>
        <div class="pt-8 border-t border-white/10 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-gray-500">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">View on Google Maps</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;0,900;1,700&family=Inter:wght@400;500;600;700;800&display=swap');

:root {
  font-family: 'Inter', sans-serif;
}

h1, h2, h3, .font-serif {
  font-family: 'Playfair Display', serif;
}

.scroll-smooth {
  scroll-behavior: smooth;
}

/* Accessible focus ring */
*:focus-visible {
  outline: none;
  ring: 2px;
  ring-offset: 2px;
  ring-color: var(--brand);
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>

</template>
</style>
</template>
