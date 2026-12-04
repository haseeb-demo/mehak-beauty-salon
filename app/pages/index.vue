<script setup lang="ts">
import { ref } from 'vue'

const business = {
  title: 'MEHAK BEAUTY SALON',
  category: 'Beauty salon',
  address: 'Hostel city, Lane 10 Street 3, Meherban Colony Chatta Bakhtawar, Islamabad, 44000, Pakistan',
  phone: '+92 318 5199560',
  review_count: 112,
  review_rating: 4.8,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLe2rcPPqgyA1O8f0ueHJCGtLLULW2fpbjsiHY4qV_dGiKXeI-SBtjO0deEMQP9tHOBIFKzUbL4-lbms7X7v7bgr7KraTvrlUqSfpugEotO37rxrgcT-RHyt8ciz2eHE13xpEc6e8yThjCh6=w408-h352-k-no',
  map_link: 'https://www.google.com/maps/place/MEHAK+BEAUTY+SALON/data=!4m7!3m6!1s0x38dfeb8dfadec7dd:0x31804a60c516f560!8m2!3d33.6575118!4d73.1566957!16s%2Fg%2F11yq6n79x7!19sChIJ3cfe-o3r3zgRYPUWxWBKgDE?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  open_hours: {
    Monday: 'Open 24 hours',
    Tuesday: 'Open 24 hours',
    Wednesday: 'Open 24 hours',
    Thursday: 'Open 24 hours',
    Friday: 'Open 24 hours',
    Saturday: 'Open 24 hours',
    Sunday: 'Open 24 hours'
  },
  user_reviews: [
    {
      Name: 'Alishba Rafique',
      Rating: 5,
      Description: 'I had a wonderful experience with the whitening facial! My skin feels so fresh, smooth, and glowing. The treatment was very relaxing, and I absolutely loved the results. Highly satisfied with the service and would definitely recommend it to everyone ❤️✨',
      When: '2 weeks ago'
    },
    {
      Name: 'Pure soul 5670',
      Rating: 4,
      Description: 'Amazing experience specially the efforts made by super talented and all rounder staff....satisfied with the services specially the way you ve guided and provided me options for hair color Mx plus the way you n your staff treat customers is truely amazing.....very good experience',
      When: 'a month ago'
    },
    {
      Name: 'Faryal Masood',
      Rating: 5,
      Description: 'The staff was very friendly and expert. The final look was just perfect and the environment was very clean and comfortable. Best thing is their prices are very reasonable even for students. Highly Recommended! 5/5',
      When: 'a month ago'
    },
    {
      Name: 'Wasna Masood',
      Rating: 5,
      Description: 'Amazing service at very reasonable prices! The work is excellent and the owner is such a sweet and cooperative person. Loved it\nHighly recommended',
      When: 'a month ago'
    },
    {
      Name: 'Saiqa Abbasi',
      Rating: 5,
      Description: 'Amazing service quality. The best thing about them is the personalized touch they give to every customer and guide you so well. Mehak beauty salon always feels like home where i can go and get all the pampering done.',
      When: '2 months ago'
    }
  ]
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: 'Experience premium beauty treatments, soothing facials, expert hair styling, and personalized pampering at Mehak Beauty Salon in Islamabad.',
  ogTitle: `${business.title} | ${business.category}`,
  ogDescription: 'Experience premium beauty treatments, soothing facials, expert hair styling, and personalized pampering at Mehak Beauty Salon in Islamabad.'
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

const mobileMenuOpen = ref(false)
const services = [
  { name: 'Whitening & Glow Facials', description: 'Rejuvenating skin treatments designed to leave your skin fresh, smooth, and radiant.', icon: 'i-lucide-sparkles' },
  { name: 'Expert Hair Styling & Color', description: 'Professional hair coloring, expert consultations, and stunning styling tailored to you.', icon: 'i-lucide-scissors' },
  { name: 'Bridal & Party Makeup', description: 'Flawless looks for your special occasions delivered by experienced professionals.', icon: 'i-lucide-heart' },
  { name: 'Relaxing Spa & Pampering', description: 'Comprehensive wellness and self-care treatments in a clean, welcoming environment.', icon: 'i-lucide-flower-2' }
]
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900 font-sans selection:rose-100 selection:text-rose-900">
      <!-- Header -->
      <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          <a href="#" class="flex items-center gap-2">
            <span class="w-10 h-10 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center font-bold text-xl shadow-sm">M</span>
            <span class="font-bold tracking-tight text-lg sm:text-xl text-gray-900">Mehak Beauty Salon</span>
          </a>

          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
            <a href="#about" class="hover:text-rose-600 transition-colors">About</a>
            <a href="#services" class="hover:text-rose-600 transition-colors">Services</a>
            <a href="#reviews" class="hover:text-rose-600 transition-colors">Reviews</a>
            <a href="#hours" class="hover:text-rose-600 transition-colors">Hours</a>
            <a href="#contact" class="hover:text-rose-600 transition-colors">Contact</a>
          </nav>

          <div class="hidden md:flex items-center gap-4">
            <UButton :to="`tel:${business.phone}`" color="neutral" variant="outline" icon="i-lucide-phone" size="md">
              {{ business.phone }}
            </UButton>
            <UButton :to="business.map_link" target="_blank" color="error" variant="solid" icon="i-lucide-map-pin" size="md">
              Get Directions
            </UButton>
          </div>

          <button class="md:hidden p-2 text-gray-700 hover:text-rose-600" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Toggle menu">
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
          </button>
        </div>

        <!-- Mobile Menu -->
        <div v-if="mobileMenuOpen" class="md:hidden border-b border-gray-100 bg-white px-4 py-6 space-y-4 shadow-lg">
          <nav class="flex flex-col space-y-3 font-medium text-gray-700">
            <a href="#about" @click="mobileMenuOpen = false" class="hover:text-rose-600 py-1">About</a>
            <a href="#services" @click="mobileMenuOpen = false" class="hover:text-rose-600 py-1">Services</a>
            <a href="#reviews" @click="mobileMenuOpen = false" class="hover:text-rose-600 py-1">Reviews</a>
            <a href="#hours" @click="mobileMenuOpen = false" class="hover:text-rose-600 py-1">Hours</a>
            <a href="#contact" @click="mobileMenuOpen = false" class="hover:text-rose-600 py-1">Contact</a>
          </nav>
          <div class="pt-4 border-t border-gray-100 flex flex-col gap-3">
            <UButton :to="`tel:${business.phone}`" color="neutral" variant="outline" icon="i-lucide-phone" block>
              Call Now
            </UButton>
            <UButton :to="business.map_link" target="_blank" color="error" variant="solid" icon="i-lucide-map-pin" block>
              Get Directions
            </UButton>
          </div>
        </div>
      </header>

      <main>
        <!-- Hero Section -->
        <section class="relative py-20 lg:py-32 overflow-hidden bg-gradient-to-b from-rose-50/50 to-white">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
              <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-100/80 text-rose-700 text-xs font-semibold tracking-wide uppercase">
                  <UIcon name="i-lucide-star" class="w-4 h-4 text-amber-500 fill-amber-500" />
                  <span>{{ business.review_rating }} Star Rating ({{ business.review_count }}+ Reviews)</span>
                </div>
                
                <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-gray-900 leading-tight">
                  Discover Your True Glow at <span class="text-rose-600">{{ business.title }}</span>
                </h1>
                
                <p class="text-lg sm:text-xl text-gray-600 max-w-2xl mx-auto lg:mx-0">
                  Your neighborhood sanctuary for professional beauty treatments, expert hair styling, relaxing facials, and personalized pampering in Islamabad.
                </p>

                <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-4">
                  <UButton :to="business.map_link" target="_blank" color="error" size="xl" icon="i-lucide-calendar" class="shadow-lg shadow-rose-600/20">
                    Visit Our Salon
                  </UButton>
                  <UButton :to="`tel:${business.phone}`" color="neutral" variant="outline" size="xl" icon="i-lucide-phone">
                    Call {{ business.phone }}
                  </UButton>
                </div>

                <div class="pt-6 flex items-center justify-center lg:justify-start gap-6 text-sm text-gray-500">
                  <div class="flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle-2" class="w-5 h-5 text-rose-600" />
                    <span>Friendly Expert Staff</span>
                  </div>
                  <div class="flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle-2" class="w-5 h-5 text-rose-600" />
                    <span>Student-Friendly Prices</span>
                  </div>
                </div>
              </div>

              <div class="lg:col-span-5 relative">
                <div class="relative mx-auto max-w-md lg:max-w-none">
                  <div class="absolute -inset-4 bg-rose-200/50 rounded-3xl blur-2xl -z-10"></div>
                  <img 
                    :src="business.thumbnail" 
                    :alt="business.title"
                    class="rounded-3xl shadow-2xl object-cover w-full h-[420px] sm:h-[480px] border border-white/50"
                  />
                  <div class="absolute bottom-6 left-6 right-6 bg-white/90 backdrop-blur-md p-4 rounded-2xl shadow-lg border border-gray-100 flex items-center gap-4">
                    <div class="w-12 h-12 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center flex-shrink-0">
                      <UIcon name="i-lucide-award" class="w-6 h-6" />
                    </div>
                    <div>
                      <p class="font-bold text-gray-900 text-sm">Top-Rated Experience</p>
                      <p class="text-xs text-gray-500">Loved by 100+ satisfied clients every month</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Trust / Highlights Section -->
        <section class="py-12 bg-gray-50 border-y border-gray-100">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
              <div class="p-6 bg-white rounded-2xl shadow-sm border border-gray-100">
                <p class="text-3xl font-extrabold text-rose-600">{{ business.review_rating }} / 5.0</p>
                <p class="text-sm font-medium text-gray-600 mt-1">Google Rating</p>
              </div>
              <div class="p-6 bg-white rounded-2xl shadow-sm border border-gray-100">
                <p class="text-3xl font-extrabold text-gray-900">{{ business.review_count }}+</p>
                <p class="text-sm font-medium text-gray-600 mt-1">Happy Clients</p>
              </div>
              <div class="p-6 bg-white rounded-2xl shadow-sm border border-gray-100">
                <p class="text-3xl font-extrabold text-gray-900">24/7</p>
                <p class="text-sm font-medium text-gray-600 mt-1">Open All Week</p>
              </div>
              <div class="p-6 bg-white rounded-2xl shadow-sm border border-gray-100">
                <p class="text-3xl font-extrabold text-gray-900">100%</p>
                <p class="text-sm font-medium text-gray-600 mt-1">Dedicated Care</p>
              </div>
            </div>
          </div>
        </section>

        <!-- About Section -->
        <section id="about" class="py-20 lg:py-28 bg-white">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
              <div class="lg:col-span-6">
                <div class="grid grid-cols-2 gap-4">
                  <img :src="business.thumbnail" alt="Salon Interior" class="rounded-2xl object-cover w-full h-64 shadow-md" />
                  <div class="bg-rose-50 rounded-2xl p-6 flex flex-col justify-center text-rose-900 shadow-sm border border-rose-100">
                    <UIcon name="i-lucide-heart-handshake" class="w-8 h-8 text-rose-600 mb-3" />
                    <h3 class="font-bold text-lg mb-1">Personalized Touch</h3>
                    <p class="text-xs text-rose-700/80 leading-relaxed">Every visitor receives customized guidance and tailored treatments for ultimate relaxation and pampering.</p>
                  </div>
                </div>
              </div>

              <div class="lg:col-span-6 space-y-6">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-50 text-rose-700 text-xs font-semibold uppercase tracking-wider">
                  About Our Salon
                </div>
                <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
                  Where Elegance Meets Exceptional Care
                </h2>
                <p class="text-gray-600 leading-relaxed text-base sm:text-lg">
                  Located in the heart of Meherban Colony, Islamabad, <strong class="text-gray-900">{{ business.title }}</strong> is your premier destination for self-care and professional beauty transformations. Our talented and versatile staff ensure a clean, comfortable, and friendly atmosphere that feels just like home.
                </p>
                <p class="text-gray-600 leading-relaxed text-base">
                  Whether you are looking for a refreshing whitening facial, a stunning new hair color, or a complete makeover for a special event, we provide top-tier services with student-friendly pricing without ever compromising on quality.
                </p>
                
                <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center flex-shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="w-4 h-4" />
                    </div>
                    <span class="text-sm font-medium text-gray-700">Super talented & friendly staff</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center flex-shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="w-4 h-4" />
                    </div>
                    <span class="text-sm font-medium text-gray-700">Clean & comfortable environment</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center flex-shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="w-4 h-4" />
                    </div>
                    <span class="text-sm font-medium text-gray-700">Reasonable pricing for students</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center flex-shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="w-4 h-4" />
                    </div>
                    <span class="text-sm font-medium text-gray-700">Open 24 hours for convenience</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Services / Offerings Section -->
        <section id="services" class="py-20 lg:py-28 bg-gray-50 border-t border-gray-100">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-50 text-rose-700 text-xs font-semibold uppercase tracking-wider">
                Our Offerings
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
                Services Tailored For Your Beauty
              </h2>
              <p class="text-gray-600 text-base sm:text-lg">
                Pamper yourself with our specialized treatments designed to enhance your natural radiance and style.
              </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
              <div v-for="service in services" :key="service.name" class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow group">
                <div class="w-14 h-14 rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center mb-6 group-hover:bg-rose-600 group-hover:text-white transition-colors">
                  <UIcon :name="service.icon" class="w-7 h-7" />
                </div>
                <h3 class="text-xl font-bold text-gray-900 mb-2">{{ service.name }}</h3>
                <p class="text-gray-600 text-sm leading-relaxed">{{ service.description }}</p>
              </div>
            </div>

            <div class="mt-12 text-center">
              <UButton :to="business.map_link" target="_blank" color="error" variant="solid" size="lg" icon="i-lucide-calendar">
                Book Your Visit Today
              </UButton>
            </div>
          </div>
        </section>

        <!-- Why Choose Us -->
        <section class="py-20 lg:py-28 bg-white">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-50 text-rose-700 text-xs font-semibold uppercase tracking-wider">
                Why Choose Mehak
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
                The Ultimate Pampering Experience
              </h2>
              <p class="text-gray-600 text-base sm:text-lg">
                Here is why our clients love returning to us for all their beauty needs.
              </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
              <div class="p-8 rounded-2xl bg-rose-50/55 border border-rose-100/60 space-y-4">
                <div class="w-12 h-12 rounded-xl bg-rose-600 text-white flex items-center justify-center font-bold text-lg">01</div>
                <h3 class="text-xl font-bold text-gray-900">Expert Guidance & Options</h3>
                <p class="text-gray-600 text-sm leading-relaxed">
                  Our professional team guides you through customized options, ensuring you get the exact look and hair color you desire.
                </p>
              </div>

              <div class="p-8 rounded-2xl bg-rose-50/55 border border-rose-100/60 space-y-4">
                <div class="w-12 h-12 rounded-xl bg-rose-600 text-white flex items-center justify-center font-bold text-lg">02</div>
                <h3 class="text-xl font-bold text-gray-900">Warm & Cooperative Owner</h3>
                <p class="text-gray-600 text-sm leading-relaxed">
                  Experience a welcoming, home-like environment with sweet and attentive management dedicated to your complete satisfaction.
                </p>
              </div>

              <div class="p-8 rounded-2xl bg-rose-50/55 border border-rose-100/60 space-y-4">
                <div class="w-12 h-12 rounded-xl bg-rose-600 text-white flex items-center justify-center font-bold text-lg">03</div>
                <h3 class="text-xl font-bold text-gray-900">Student-Friendly Pricing</h3>
                <p class="text-gray-600 text-sm leading-relaxed">
                  High-end salon services and premium products offered at exceptionally reasonable rates suitable for everyone.
                </p>
              </div>
            </div>
          </div>
        </section>

        <!-- Customer Reviews / Testimonials -->
        <section id="reviews" class="py-20 lg:py-28 bg-gray-50 border-t border-gray-100">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-50 text-rose-700 text-xs font-semibold uppercase tracking-wider">
                Testimonials
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
                Loved By Our Clients
              </h2>
              <p class="text-gray-600 text-base sm:text-lg">
                Read authentic reviews from clients who experienced our services.
              </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
              <div v-for="review in business.user_reviews" :key="review.review_id" class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 flex flex-col justify-between">
                <div class="space-y-4">
                  <div class="flex items-center gap-1">
                    <UIcon v-for="n in review.Rating" :key="n" name="i-lucide-star" class="w-4 h-4 text-amber-500 fill-amber-500" />
                  </div>
                  <p class="text-gray-700 text-sm leading-relaxed italic">"{{ review.Description }}"</p>
                </div>
                <div class="pt-6 mt-6 border-t border-gray-100 flex items-center justify-between">
                  <span class="font-bold text-gray-900 text-sm">{{ review.Name }}</span>
                  <span class="text-xs text-gray-400">{{ review.When }}</span>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Opening Hours & Location Section -->
        <section id="hours" class="py-20 lg:py-28 bg-white">
          <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
              <!-- Opening Hours -->
              <div class="lg:col-span-6 bg-rose-50/40 p-8 sm:p-10 rounded-3xl border border-rose-100">
                <div class="flex items-center gap-3 mb-6">
                  <div class="w-12 h-12 rounded-2xl bg-rose-600 text-white flex items-center justify-center">
                    <UIcon name="i-lucide-clock" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="text-2xl font-bold text-gray-900">Opening Hours</h3>
                    <p class="text-sm text-gray-500">Available to serve you anytime</p>
                  </div>
                </div>

                <div class="space-y-3">
                  <div v-for="(hours, day) in business.open_hours" :key="day" class="flex items-center justify-between py-3 border-b border-rose-100/60 text-sm font-medium">
                    <span class="text-gray-800">{{ day }}</span>
                    <span class="text-rose-600 font-semibold bg-rose-100/60 px-3 py-1 rounded-full text-xs">{{ hours }}</span>
                  </div>
                </div>

                <div class="mt-8 p-4 bg-white rounded-2xl border border-rose-100 flex items-center gap-3">
                  <UIcon name="i-lucide-sparkles" class="w-5 h-5 text-rose-600 flex-shrink-0" />
                  <p class="text-xs text-gray-600">Open 24 hours daily. Walk-ins are always warmly welcomed!</p>
                </div>
              </div>

              <!-- Location / Visit Us -->
              <div id="contact" class="lg:col-span-6 bg-gray-50 p-8 sm:p-10 rounded-3xl border border-gray-100 flex flex-col justify-between">
                <div class="space-y-6">
                  <div class="flex items-center gap-3">
                    <div class="w-12 h-12 rounded-2xl bg-gray-900 text-white flex items-center justify-center">
                      <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                    </div>
                    <div>
                      <h3 class="text-2xl font-bold text-gray-900">Visit Us</h3>
                      <p class="text-sm text-gray-500">Find us in Islamabad</p>
                    </div>
                  </div>

                  <div class="space-y-4 text-sm text-gray-600">
                    <div class="flex items-start gap-3">
                      <UIcon name="i-lucide-navigation" class="w-5 h-5 text-rose-600 flex-shrink-0 mt-0.5" />
                      <span>{{ business.address }}</span>
                    </div>
                    <div class="flex items-center gap-3">
                      <UIcon name="i-lucide-phone" class="w-5 h-5 text-rose-600 flex-shrink-0" />
                      <a :href="`tel:${business.phone}`" class="hover:text-rose-600 font-semibold">{{ business.phone }}</a>
                    </div>
                  </div>
                </div>

                <div class="pt-8 mt-8 border-t border-gray-200">
                  <UButton :to="business.map_link" target="_blank" color="error" size="xl" icon="i-lucide-map" block class="shadow-md">
                    Get Directions on Google Maps
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </section>
      </main>

      <!-- Footer -->
      <footer class="bg-gray-900 text-white py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-4 gap-10 pb-12 border-b border-gray-800">
            <div class="md:col-span-2 space-y-4">
              <div class="flex items-center gap-2">
                <span class="w-8 h-8 rounded-lg bg-rose-600 text-white flex items-center justify-center font-bold text-lg">M</span>
                <span class="font-bold tracking-tight text-lg text-white">Mehak Beauty Salon</span>
              </div>
              <p class="text-gray-400 text-sm max-w-md leading-relaxed">
                Your trusted neighborhood beauty salon offering professional facials, hair treatments, and personalized pampering in Hostel City, Islamabad.
              </p>
            </div>

            <div class="space-y-4">
              <p class="font-bold text-sm text-white uppercase tracking-wider">Quick Links</p>
              <ul class="space-y-2 text-sm text-gray-400">
                <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
                <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
                <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
                <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
                <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
              </ul>
            </div>

            <div class="space-y-4">
              <p class="font-bold text-sm text-white uppercase tracking-wider">Contact Info</p>
              <ul class="space-y-2 text-sm text-gray-400">
                <li>{{ business.phone }}</li>
                <li>Hostel City, Lane 10 Street 3, Islamabad</li>
                <li class="pt-2">
                  <UButton :to="business.map_link" target="_blank" color="error" variant="soft" size="xs" icon="i-lucide-map-pin">
                    Open in Maps
                  </UButton>
                </li>
              </ul>
            </div>
          </div>

          <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
            <p>&copy; {{ new Date().getFullYear() }} Mehak Beauty Salon. All rights reserved.</p>
            <p>Designed with care for exceptional client experiences.</p>
          </div>
        </div>
      </footer>
    </div>
  </UApp>
</template>
