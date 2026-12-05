<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  longitude: 73.1566957,
  input_id: "f56852cd-755a-4a92-a0e5-cb24dab882d4",
  link: "https://www.google.com/maps/place/MEHAK+BEAUTY+SALON/data=!4m7!3m6!1s0x38dfeb8dfadec7dd:0x31804a60c516f560!8m2!3d33.6575118!4d73.1566957!16s%2Fg%2F11yq6n79x7!19sChIJ3cfe-o3r3zgRYPUWxWBKgDE?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  cid: "3566932684361364832",
  title: "MEHAK BEAUTY SALON",
  categories: ["Beauty salon"],
  category: "Beauty salon",
  address: "Hostel city, Lane 10 Street 3, Meherban Colony Chatta Bakhtawar, Islamabad, 44000, Pakistan",
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  popular_times: {},
  web_site: "",
  phone: "+92 318 5199560",
  plus_code: "M554+2M Islamabad, Pakistan",
  review_count: 112,
  review_rating: 4.8,
  reviews_per_rating: { "1": 3, "2": 0, "3": 0, "4": 5, "5": 104 },
  latitude: 33.6575118,
  longtitude: 73.1566957,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLe2rcPPqgyA1O8f0ueHJCGtLLULW2fpbjsiHY4qV_dGiKXeI-SBtjO0deEMQP9tHOBIFKzUbL4-lbms7X7v7bgr7KraTvrlUqSfpugEotO37rxrgcT-RHyt8ciz2eHE13xpEc6e8yThjCh6=w408-h352-k-no",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x38dfeb8dfadec7dd:0x31804a60c516f560",
  street_view_url: "",
  place_id: "ChIJ3cfe-o3r3zgRYPUWxWBKgDE",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  owner: { id: "105604140067087876360", name: "MEHAK BEAUTY SALON (Owner)", link: "https://www.google.com/maps/contrib/105604140067087876360" },
  complete_address: { borough: "Meherban Colony Chatta Bakhtawar", street: "Hostel city, Lane 10 Street 3", city: "Islamabad", postal_code: "44000", state: "", country: "PK" },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [
    {
      Name: "Alishba Rafique",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXsJvuicZupOilaoYCE2Wst9LU37yTZR44r6Z1A9skLRDZBNU3NqA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a wonderful experience with the whitening facial! My skin feels so fresh, smooth, and glowing. The treatment was very relaxing, and I absolutely loved the results. Highly satisfied with the service and would definitely recommend it to everyone ❤️✨",
      Images: null,
      When: "2 weeks ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25OWFpETkZTMG96V0ZSbWQyWkliMVpaWDNNNWVVRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/116191099126760321791/reviews?hl=en-US",
      published_at: "2026-11-18T16:40:48.238793Z"
    },
    {
      Name: "Pure soul 5670",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjW79EPEy5AkdYtw5KK08pTf1lYNBiUWOjgtpa8aHkAYbaieEho=s120-c-rp-mo-br100",
      Rating: 4,
      Description: "Amazing experience specially the efforts made by super talented and all rounder staff....satisfied with the services specially the way you ve guided and provided me options for hair color Mx plus the way you n your staff treat customers is truely amazing.....very good experience",
      Images: null,
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25kNlQxVmpjRFJDVVdNelJuZDNWVWxqVTJWaVJWRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 4,
      author_url: "https://www.google.com/maps/contrib/101945973418775647520/reviews?hl=en-US",
      published_at: "2026-10-24T14:24:17.538487Z"
    },
    {
      Name: "Faryal Masood",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIXcOFAn26KCvlLQWKYtUf2fTd0v1eDQjRLjVlRjNrxDx0ZfA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "The staff was very friendly and expert. The final look was just perfect and the environment was very clean and comfortable. Best thing is their prices are very reasonable even for students. Highly Recommended! 5/5",
      Images: null,
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21WcmFYSk1NVzFxZDB0blZWTlFTbUptT1ROWlNuYxAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/102459361961340579192/reviews?hl=en-US",
      published_at: "2026-10-06T11:45:18.600921Z"
    },
    {
      Name: "Wasna Masood",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIe2mYf9s9z-mbKMV9B7Qg2zsKxjHRCe-x11FVtZkxd0Kl7Xg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Amazing service at very reasonable prices! The work is excellent and the owner is such a sweet and cooperative person. Loved it\nHighly recommended",
      Images: null,
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25CRFVWWkxTbHBPTlRWNFQxSkxjR2QxWkdSWWRXYxAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/110074017848838566842/reviews?hl=en-US",
      published_at: "2026-10-28T19:26:53.594116Z"
    },
    {
      Name: "Saiqa Abbasi",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJFJLou1BnK-LPJ8XN4Qcsj1rpTmhr27iJTbmsjWS3Vk4xVYg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Amazing service quality. The best thing about them is the personalized touch they give to every customer and guide you so well. Mehak beauty salon always feels like home where i can go and get all the pampering done.\nRawalpindi",
      Images: null,
      When: "2 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2pOaFRuWnlOVkprWVc5VVgwUnJiVUoyV0hCRVUzYxAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/102662022071797380190/reviews?hl=en-US",
      published_at: "2026-09-14T11:26:45.20379Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
}

const b = computed(() => live.value || fallbackData)

const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res && res.toLowerCase() !== 'n/a' ? res : ''
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Mehak Beauty Salon')
const category = computed(() => cleanString(b.value?.category) || 'Beauty salon')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const phone = computed(() => cleanString(b.value?.phone))
const addressText = computed(() => cleanString(b.value?.address))
const reviewRating = computed(() => Number(b.value?.review_rating) || 4.8)
const reviewCount = computed(() => Number(b.value?.review_count) || 112)
const thumbnail = computed(() => cleanString(b.value?.thumbnail))

const metaTitle = computed(() => `${businessTitle.value} | ${category.value} in ${city.value}`)
const metaDescription = computed(() => `${businessTitle.value} offers exceptional beauty salon services in ${city.value}. Rated ${reviewRating.value} stars by ${reviewCount.value}+ clients. Professional care, friendly staff, and relaxing treatments.`)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: metaTitle.value,
  description: metaDescription.value,
  ogTitle: metaTitle.value,
  ogDescription: metaDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle.value,
  twitterDescription: metaDescription.value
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

// Mobile menu & interaction state
const mobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Contact form state
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

const handleContactSubmit = () => {
  if (contactForm.value.website.trim() !== '') {
    // Honeypot triggered silently
    formStatus.value = 'success'
    formMessage.value = 'Your email app should have opened. If it did not, contact us directly.'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  formStatus.value = 'sending'
  
  const recipientEmail = 'support@example.com' // fallback if no email in b
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${message}`)
  
  const mailtoLink = `mailto:${recipientEmail}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoLink
  
  formStatus.value = 'success'
  formMessage.value = `Your email app should have opened with your message ready to send.`
}

const todayName = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const d = new Date()
  todayName.value = days[d.getDay()] || ''
})

const openHoursMap = computed(() => {
  const hours = b.value?.open_hours
  if (!hours || typeof hours !== 'object') return []
  const order = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return order.map(day => ({
    day,
    times: Array.isArray(hours[day]) ? hours[day] : ['Hours available upon request']
  }))
})

const safeReviews = computed(() => {
  const revs = b.value?.user_reviews
  if (!Array.isArray(revs)) return []
  return revs.slice(0, 6)
})

const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  const addr = addressText.value
  if (addr) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addr)}&z=15&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  }
  const addr = addressText.value
  if (addr) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addr)}`
  }
  return '#'
})
</script>

<template>
  <div class="min-h-dvh bg-stone-50 text-stone-900 font-sans antialiased selection:bg-rose-100 selection:text-rose-900">
    <!-- Skip link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-rose-700">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 text-xl font-serif font-medium tracking-wide text-stone-900">
          <span class="text-rose-600 font-semibold">{{ businessTitle }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-rose-600 transition-colors">About</a>
          <a href="#services" class="hover:text-rose-600 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-rose-600 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-rose-600 transition-colors">Hours</a>
          <a href="#location" class="hover:text-rose-600 transition-colors">Location</a>
          <a href="#contact" class="hover:text-rose-600 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center justify-center px-4 py-2.5 text-sm font-medium rounded-full bg-rose-600 text-white hover:bg-rose-700 transition-colors shadow-xs">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
          <a v-else href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 text-sm font-medium rounded-full bg-rose-600 text-white hover:bg-rose-700 transition-colors shadow-xs">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="toggleMobileMenu" 
          class="md:hidden p-2 text-stone-700 hover:text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-rose-500 rounded-lg"
          aria-label="Toggle navigation menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-stone-200 px-4 pt-2 pb-6 space-y-3">
        <a @click="closeMobileMenu" href="#about" class="block py-2 text-stone-700 font-medium hover:text-rose-600">About</a>
        <a @click="closeMobileMenu" href="#services" class="block py-2 text-stone-700 font-medium hover:text-rose-600">Services</a>
        <a @click="closeMobileMenu" href="#reviews" class="block py-2 text-stone-700 font-medium hover:text-rose-600">Reviews</a>
        <a @click="closeMobileMenu" href="#hours" class="block py-2 text-stone-700 font-medium hover:text-rose-600">Hours</a>
        <a @click="closeMobileMenu" href="#location" class="block py-2 text-stone-700 font-medium hover:text-rose-600">Location</a>
        <a @click="closeMobileMenu" href="#contact" class="block py-2 text-stone-700 font-medium hover:text-rose-600">Contact</a>
        <div class="pt-2">
          <a v-if="phone" :href="`tel:${phone}`" class="w-full flex items-center justify-center px-4 py-2.5 text-sm font-medium rounded-full bg-rose-600 text-white">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-stone-900 text-white overflow-hidden py-24 lg:py-32">
        <div class="absolute inset-0 z-0 opacity-40">
          <img 
            v-if="thumbnail" 
            :src="thumbnail" 
            alt="Salon Interior" 
            class="w-full h-full object-cover" 
            fetchpriority="high"
            loading="eager"
            referrerpolicy="no-referrer"
          />
          <div class="absolute inset-0 bg-linear-to-r from-stone-950 via-stone-900/80 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 backdrop-blur-md text-rose-300 text-xs font-medium tracking-wide mb-6">
              <UIcon name="i-lucide-sparkles" class="w-3.5 h-3.5" />
              <span>{{ category }} in {{ city }}</span>
            </div>
            
            <h1 class="text-4xl sm:text-6xl font-serif font-normal tracking-tight text-white mb-6 text-balance">
              {{ businessTitle }}
            </h1>

            <p class="text-lg sm:text-xl text-stone-300 font-light mb-8 max-w-2xl text-pretty">
              Experience personalized pampering, expert hair and skincare treatments, and professional beauty care in a relaxing environment designed for your comfort.
            </p>

            <div class="flex flex-col sm:flex-row gap-4 items-stretch sm:items-center">
              <a 
                v-if="phone" 
                :href="`tel:${phone}`" 
                class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium rounded-full bg-rose-600 text-white hover:bg-rose-500 transition-colors shadow-lg shadow-rose-900/20"
              >
                <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                Call {{ phone }}
              </a>
              <a 
                href="#contact" 
                class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium rounded-full bg-white/10 backdrop-blur-md text-white hover:bg-white/20 transition-colors border border-white/20"
              >
                Send an Enquiry
              </a>
            </div>

            <div v-if="reviewRating && reviewCount" class="mt-12 flex items-center gap-4 pt-6 border-t border-white/10">
              <div class="flex items-center text-amber-400">
                <template v-for="i in 5" :key="i">
                  <UIcon name="i-lucide-star" class="w-5 h-5 fill-current" />
                </template>
              </div>
              <div class="text-sm text-stone-300">
                <span class="font-semibold text-white">{{ reviewRating }}</span> out of 5 stars based on <span class="font-semibold text-white">{{ reviewCount }}</span> verified reviews
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Trust Bar -->
      <section class="bg-white border-b border-stone-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-2xl bg-stone-50">
              <div class="text-rose-600 mb-1 flex justify-center">
                <UIcon name="i-lucide-award" class="w-6 h-6" />
              </div>
              <div class="text-lg font-serif font-semibold text-stone-900">{{ reviewRating }} / 5.0</div>
              <div class="text-xs text-stone-500 mt-0.5">Top Rated Service</div>
            </div>
            <div class="p-4 rounded-2xl bg-stone-50">
              <div class="text-rose-600 mb-1 flex justify-center">
                <UIcon name="i-lucide-users" class="w-6 h-6" />
              </div>
              <div class="text-lg font-serif font-semibold text-stone-900">{{ reviewCount }}+ Clients</div>
              <div class="text-xs text-stone-500 mt-0.5">Satisfied Customers</div>
            </div>
            <div class="p-4 rounded-2xl bg-stone-50">
              <div class="text-rose-600 mb-1 flex justify-center">
                <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
              </div>
              <div class="text-lg font-serif font-semibold text-stone-900">{{ city }}</div>
              <div class="text-xs text-stone-500 mt-0.5">Convenient Location</div>
            </div>
            <div class="p-4 rounded-2xl bg-stone-50">
              <div class="text-rose-600 mb-1 flex justify-center">
                <UIcon name="i-lucide-clock" class="w-6 h-6" />
              </div>
              <div class="text-lg font-serif font-semibold text-stone-900">Flexible Hours</div>
              <div class="text-xs text-stone-500 mt-0.5">Ready to Serve You</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-rose-600 text-sm font-medium tracking-wider uppercase">
                <span class="w-8 h-px bg-rose-600"></span>
                About Our Salon
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-serif font-normal text-stone-900 text-balance">
                Your premier destination for relaxation and beauty care in {{ city }}.
              </h2>

              <p class="text-stone-600 leading-relaxed font-light">
                At {{ businessTitle }}, we pride ourselves on offering professional treatments tailored to your unique style and needs. Whether you are looking for a refreshing whitening facial, customized hair coloring, or complete pampering, our talented and experienced staff ensure a wonderful experience from start to finish.
              </p>

              <p class="text-stone-600 leading-relaxed font-light">
                Customer reviews frequently highlight our friendly staff, clean and comfortable environment, and exceptional attention to detail. We strive to make every visit feel like home.
              </p>

              <div class="pt-4 flex items-center gap-6">
                <div>
                  <div class="text-2xl font-serif font-semibold text-stone-900">100+</div>
                  <div class="text-xs text-stone-500">Happy Reviews</div>
                </div>
                <div class="w-px h-10 bg-stone-200"></div>
                <div>
                  <div class="text-2xl font-serif font-semibold text-stone-900">Expert</div>
                  <div class="text-xs text-stone-500">Talented Staff</div>
                </div>
                <div class="w-px h-10 bg-stone-200"></div>
                <div>
                  <div class="text-2xl font-serif font-semibold text-stone-900">Friendly</div>
                  <div class="text-xs text-stone-500">Atmosphere</div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="relative rounded-3xl overflow-hidden shadow-2xl bg-stone-100 aspect-4/3">
                <img 
                  v-if="thumbnail" 
                  :src="thumbnail" 
                  alt="Salon treatment showcase" 
                  class="w-full h-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="w-full h-full flex items-center justify-center text-stone-400">
                  <UIcon name="i-lucide-image" class="w-12 h-12" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-stone-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-rose-600 text-sm font-medium tracking-wider uppercase mb-2 block">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-normal text-stone-900">Popular Services & Treatments</h2>
            <p class="text-stone-600 mt-3 font-light">Discover our range of professional beauty and wellness treatments tailored for you.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl shadow-xs border border-stone-200/60 flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-sparkles" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-serif font-medium text-stone-900 mb-3">Whitening Facials</h3>
                <p class="text-stone-600 font-light text-sm leading-relaxed">
                  Refreshing and relaxing facial treatments designed to leave your skin feeling fresh, smooth, and naturally glowing. Highly praised by our clients.
                </p>
              </div>
              <div class="mt-8 pt-4 border-t border-stone-100 flex items-center justify-between text-xs text-stone-500 font-medium">
                <span>Relaxing Treatment</span>
                <span class="text-rose-600">Popular</span>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl shadow-xs border border-stone-200/60 flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-scissors" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-serif font-medium text-stone-900 mb-3">Hair Styling & Coloring</h3>
                <p class="text-stone-600 font-light text-sm leading-relaxed">
                  Expert guidance and professional styling options for hair coloring, cuts, and transformations provided by our talented team.
                </p>
              </div>
              <div class="mt-8 pt-4 border-t border-stone-100 flex items-center justify-between text-xs text-stone-500 font-medium">
                <span>Custom Options</span>
                <span class="text-rose-600">Expert Staff</span>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl shadow-xs border border-stone-200/60 flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-heart" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-serif font-medium text-stone-900 mb-3">Pampering & Care</h3>
                <p class="text-stone-600 font-light text-sm leading-relaxed">
                  A complete personalized touch for every customer, ensuring a comfortable environment where you can unwind and rejuvenate.
                </p>
              </div>
              <div class="mt-8 pt-4 border-t border-stone-100 flex items-center justify-between text-xs text-stone-500 font-medium">
                <span>Personalized Touch</span>
                <span class="text-rose-600">Welcoming</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-rose-600 text-sm font-medium tracking-wider uppercase block">Why Choose Us</span>
              <h2 class="text-3xl sm:text-4xl font-serif font-normal text-stone-900">
                Experience excellence with every visit.
              </h2>
              <p class="text-stone-600 font-light leading-relaxed">
                Our clients consistently choose us for our dedicated service quality, friendly atmosphere, and reasonable pricing structure.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3 rounded-full bg-stone-900 text-white font-medium hover:bg-stone-800 transition-colors text-sm">
                  Get in Touch
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200/60">
                <div class="text-rose-600 font-semibold mb-2 flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="w-5 h-5" />
                  Friendly & Expert Staff
                </div>
                <p class="text-sm text-stone-600 font-light">
                  Super talented and all-rounder staff members who guide you through every option and treatment.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200/60">
                <div class="text-rose-600 font-semibold mb-2 flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="w-5 h-5" />
                  Reasonable Pricing
                </div>
                <p class="text-sm text-stone-600 font-light">
                  Excellent service quality at very reasonable prices, making it accessible and loved by all clients.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200/60">
                <div class="text-rose-600 font-semibold mb-2 flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="w-5 h-5" />
                  Clean & Comfortable
                </div>
                <p class="text-sm text-stone-600 font-light">
                  A spotless, cozy, and welcoming environment where you can completely relax and get pampered.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200/60">
                <div class="text-rose-600 font-semibold mb-2 flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="w-5 h-5" />
                  Personalized Care
                </div>
                <p class="text-sm text-stone-600 font-light">
                  Every customer receives individualized attention and expert guidance tailored to their beauty goals.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-rose-900 text-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-serif font-normal">Ready for your next pampering session?</h2>
          <p class="text-rose-100 font-light max-w-xl mx-auto text-sm sm:text-base">
            Join our growing list of satisfied clients in {{ city }}. Contact us today to schedule your visit or ask about our services.
          </p>
          <div class="flex flex-wrap justify-center gap-4 pt-2">
            <a v-if="phone" :href="`tel:${phone}`" class="px-6 py-3.5 rounded-full bg-white text-rose-900 font-medium hover:bg-stone-100 transition-colors text-sm shadow-md">
              Call {{ phone }}
            </a>
            <a href="#contact" class="px-6 py-3.5 rounded-full bg-rose-800 text-white font-medium hover:bg-rose-700 transition-colors text-sm border border-rose-700">
              Send Enquiry Form
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div>
              <span class="text-rose-600 text-sm font-medium tracking-wider uppercase mb-2 block">Testimonials</span>
              <h2 class="text-3xl sm:text-4xl font-serif font-normal text-stone-900">Selected Reviews</h2>
            </div>
            <div class="flex items-center gap-3 bg-white px-5 py-3 rounded-2xl border border-stone-200">
              <div class="flex text-amber-400">
                <template v-for="i in 5" :key="i">
                  <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" />
                </template>
              </div>
              <span class="text-sm font-semibold text-stone-900">{{ reviewRating }} / 5.0</span>
              <span class="text-xs text-stone-500">({{ reviewCount }} reviews)</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(rev, idx) in safeReviews" 
              :key="rev.review_id || idx"
              class="bg-white p-8 rounded-3xl border border-stone-200/60 shadow-xs flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center justify-between mb-4">
                  <div class="flex items-center text-amber-400">
                    <template v-for="i in (rev.Rating || 5)" :key="i">
                      <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" />
                    </template>
                  </div>
                  <span class="text-xs text-stone-400">{{ rev.When }}</span>
                </div>
                
                <p class="text-stone-700 font-light text-sm leading-relaxed mb-6">
                  "{{ rev.Description || rev.text_original }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-stone-100">
                <div class="w-10 h-10 rounded-full bg-rose-100 text-rose-700 font-semibold flex items-center justify-center overflow-hidden">
                  <img v-if="rev.ProfilePicture" :src="rev.ProfilePicture" :alt="rev.Name" class="w-full h-full object-cover" referrerpolicy="no-referrer" />
                  <span v-else>{{ rev.Name ? rev.Name.charAt(0) : 'C' }}</span>
                </div>
                <div>
                  <div class="text-sm font-medium text-stone-900">{{ rev.Name || 'Valued Customer' }}</div>
                  <div class="text-xs text-stone-500">Verified Google Review</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-rose-600 text-sm font-medium tracking-wider uppercase mb-2 block">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-serif font-normal text-stone-900">Opening Hours</h2>
            <p class="text-stone-600 mt-3 font-light">We are available to serve you throughout the week.</p>
          </div>

          <div class="bg-stone-50 rounded-3xl border border-stone-200/60 overflow-hidden shadow-xs">
            <div 
              v-for="item in openHoursMap" 
              :key="item.day"
              class="flex items-center justify-between px-6 py-4 border-b border-stone-200/60 last:border-b-0"
              :class="{ 'bg-rose-50/50 font-medium': item.day === todayName }"
            >
              <div class="flex items-center gap-3">
                <span class="text-stone-900">{{ item.day }}</span>
                <span v-if="item.day === todayName" class="text-xs bg-rose-600 text-white px-2 py-0.5 rounded-full">Today</span>
              </div>
              <div class="text-stone-600 text-sm">
                <span v-for="(timeStr, i) in item.times" :key="i">{{ timeStr }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-stone-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-rose-600 text-sm font-medium tracking-wider uppercase block">Find Us</span>
              <h2 class="text-3xl sm:text-4xl font-serif font-normal text-stone-900">Visit Our Salon</h2>
              
              <p v-if="addressText" class="text-stone-600 font-light leading-relaxed">
                {{ addressText }}
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="phone" class="flex items-center gap-3 text-stone-700">
                  <div class="w-10 h-10 rounded-full bg-white flex items-center justify-center text-rose-600 shadow-xs">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs text-stone-500">Phone Number</div>
                    <a :href="`tel:${phone}`" class="font-medium hover:text-rose-600">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-stone-700">
                  <div class="w-10 h-10 rounded-full bg-white flex items-center justify-center text-rose-600 shadow-xs">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs text-stone-500">Location</div>
                    <div class="font-medium">{{ city }}, Pakistan</div>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="directionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-full bg-rose-600 text-white font-medium hover:bg-rose-700 transition-colors text-sm shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="w-4 h-4 mr-2" />
                  Get Directions
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="relative rounded-3xl overflow-hidden shadow-xl bg-white aspect-16/9 border border-stone-200">
                <iframe 
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Salon Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-stone-400">
                  <UIcon name="i-lucide-map" class="w-12 h-12" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-rose-600 text-sm font-medium tracking-wider uppercase block">Get in Touch</span>
              <h2 class="text-3xl sm:text-4xl font-serif font-normal text-stone-900">We would love to hear from you</h2>
              <p class="text-stone-600 font-light leading-relaxed">
                Have questions about our treatments, services, or appointments? Reach out to us directly or send a message using the form.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="phone" class="flex items-center gap-4 text-stone-700">
                  <div class="w-12 h-12 rounded-2xl bg-stone-50 border border-stone-200 flex items-center justify-center text-rose-600">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs text-stone-500">Call Us</div>
                    <a :href="`tel:${phone}`" class="text-base font-medium hover:text-rose-600">{{ phone }}</a>
                  </div>
                </div>

                <div v-if="addressText" class="flex items-center gap-4 text-stone-700">
                  <div class="w-12 h-12 rounded-2xl bg-stone-50 border border-stone-200 flex items-center justify-center text-rose-600">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs text-stone-500">Visit Us</div>
                    <div class="text-sm font-medium">{{ addressText }}</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-stone-50 p-8 sm:p-10 rounded-3xl border border-stone-200/60 shadow-xs">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-input">Website</label>
                  <input type="text" id="website-input" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div>
                    <label for="name" class="block text-xs font-medium text-stone-700 uppercase mb-2">Your Name *</label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="contactForm.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-rose-500 text-sm"
                      placeholder="Alishba Rafique"
                    />
                  </div>

                  <div>
                    <label for="email" class="block text-xs font-medium text-stone-700 uppercase mb-2">Email Address *</label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="contactForm.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-rose-500 text-sm"
                      placeholder="name@example.com"
                    />
                  </div>
                </div>

                <div>
                  <label for="phone-input" class="block text-xs font-medium text-stone-700 uppercase mb-2">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone-input" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-rose-500 text-sm"
                    placeholder="+92 300 1234567"
                  />
                </div>

                <div>
                  <label for="message" class="block text-xs font-medium text-stone-700 uppercase mb-2">Your Message *</label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-rose-500 text-sm"
                    placeholder="I would like to inquire about booking a facial appointment..."
                  ></textarea>
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full py-4 rounded-full bg-rose-600 text-white font-medium hover:bg-rose-700 transition-colors text-sm shadow-md cursor-pointer flex items-center justify-center gap-2"
                  >
                    <span>Send Message via Email App</span>
                    <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                  </button>
                </div>

                <div aria-live="polite">
                  <p v-if="formStatus === 'success'" class="text-xs text-emerald-700 bg-emerald-50 p-4 rounded-xl border border-emerald-200">
                    {{ formMessage }}
                  </p>
                  <p v-if="formStatus === 'error'" class="text-xs text-rose-700 bg-rose-50 p-4 rounded-xl border border-rose-200">
                    {{ formMessage }}
                  </p>
                  <p class="text-xs text-stone-500 text-center mt-2">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          <div class="space-y-4 md:col-span-2">
            <div class="text-xl font-serif text-white font-medium">{{ businessTitle }}</div>
            <p class="text-sm font-light text-stone-400 max-w-sm">
              Professional beauty salon providing exceptional facials, hair styling, and personalized pampering in {{ city }}.
            </p>
          </div>

          <div>
            <div class="text-xs font-semibold text-white uppercase tracking-wider mb-4">Quick Links</div>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <div class="text-xs font-semibold text-white uppercase tracking-wider mb-4">Contact Info</div>
            <ul class="space-y-2 text-sm">
              <li v-if="phone"><a :href="`tel:${phone}`" class="hover:text-white transition-colors">{{ phone }}</a></li>
              <li v-if="addressText" class="text-stone-400 text-xs leading-relaxed">{{ addressText }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500">
          <div>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</div>
          <div class="mt-4 sm:mt-0">
            <span>{{ category }} &bull; {{ city }}</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-stone-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex gap-3">
      <a 
        v-if="phone" 
        :href="`tel:${phone}`" 
        class="flex-1 inline-flex items-center justify-center py-3 px-4 rounded-full bg-rose-600 text-white font-medium text-sm shadow-sm"
      >
        <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
        Call Now
      </a>
      <a 
        :href="directionsUrl" 
        target="_blank" 
        rel="noopener noreferrer" 
        class="flex-1 inline-flex items-center justify-center py-3 px-4 rounded-full bg-stone-900 text-white font-medium text-sm shadow-sm"
      >
        <UIcon name="i-lucide-navigation" class="w-4 h-4 mr-2" />
        Directions
      </a>
    </div>
  </div>
</template>
