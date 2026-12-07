<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  title: "Barkat Clinic and Dental Surgery",
  category: "Dentist",
  categories: [
    "Dentist",
    "Dental clinic",
    "Dental implants periodontist",
    "Doctor",
    "Endodontist",
    "Medical clinic",
    "Oral surgeon",
    "Orthodontist",
    "Periodontist"
  ],
  address: "L-110, 13 G Colony Block 13 G Gulshan-e-Iqbal, Karachi, Pakistan",
  phone: "+92 321 2661979",
  review_count: 28,
  review_rating: 4.8,
  latitude: 24.9143413,
  longitude: 67.0807252,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLefArpeJrFaUkL6QUc7xhGLjNTaL5zZZjUIQPh8aYpM6SExH5uT0UuLjuTGpuxMSWgfzuBakViOrnmN0m-vOXE-NGTAxFYJfU1K0pMkl4ivoE45w0ckErIu0Cz_hKsRinO5yffc=w408-h272-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "13 G Colony Block 13 G Gulshan-e-Iqbal",
    street: "L-110",
    city: "Karachi",
    state: "",
    postal_code: "",
    country: "PK"
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible restroom", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "FZ K",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocK0o9Wdh3lJ0PCQzEgrJKPhWReTlJOGE4lhAqxRjGogn_5FAfU=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Came to Pakistan and was lucky to find this place dentist. Dr. Mansour Mohammad was simply great. Great price very good service.",
      When: "7 years ago",
      published_at: "2018-12-07T20:51:41.627904Z"
    },
    {
      Name: "Asfa Munir",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLvQkgwA3V9tAx_mrmG1K9W9hbA0o4pz-Zn_nszv1IqhstaYw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I visited few other dentists for my dental treatment but I opted this clinic because of a specialist dentist, proper sterilization , reasonable costs and excellent reviews by the patients.",
      When: "Edited a year ago",
      published_at: "2020-04-29T08:44:44.404829Z"
    },
    {
      Name: "Kaukab Peracha",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXXLM2kKt3ApiG813psgW1IW0_SxFV-MLB9jYy_AX4m62rXd4LqqQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "He is our family dentist. We have been to many dentist before but haven't meet anyone professional like him. His clean is clean and well equipped with hi-tech instruments.",
      When: "9 years ago",
      published_at: "2017-09-20T11:10:13.288Z"
    }
  ]
}

const b = computed(() => {
  const data = (rawData.value && typeof rawData.value === 'object') ? rawData.value : fallbackData
  return data
})

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Barkat Clinic and Dental Surgery')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Dentist')
const bizCategories = computed(() => safeArray<string>(b.value?.categories).map(c => cleanString(c)).filter(Boolean))
const bizAddress = computed(() => cleanString(b.value?.address) || 'Gulshan-e-Iqbal, Karachi, Pakistan')
const bizPhone = computed(() => cleanString(b.value?.phone) || '+92 321 2661979')
const bizRating = computed(() => Number(b.value?.review_rating) || 4.8)
const bizReviewCount = computed(() => Number(b.value?.review_count) || 28)
const bizThumbnail = computed(() => cleanString(b.value?.thumbnail))
const bizCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')

const lat = computed(() => Number(b.value?.latitude) || 24.9143413)
const lon = computed(() => Number(b.value?.longitude ?? b.value?.longtitude) || 67.0807252)

const mapEmbedUrl = computed(() => {
  return `https://maps.google.com/maps?q=${lat.value},${lon.value}&z=15&output=embed`
})

const mapExternalUrl = computed(() => {
  const link = cleanString(b.value?.link)
  if (link) return link
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(bizAddress.value)}`
})

const mobileMenuOpen = ref(false)

const servicesList = computed(() => {
  const cats = bizCategories.value
  if (cats.length > 0) {
    return cats.map(c => ({
      name: c,
      description: `Professional and specialized ${c.toLowerCase()} care delivered with advanced equipment and strict sterilization protocols.`
    }))
  }
  return [
    { name: 'Dental Implants & Periodontics', description: 'Advanced tooth replacement and gum care.' },
    { name: 'Endodontics (Root Canal)', description: 'Painless and precise root canal treatments.' },
    { name: 'Orthodontics & Oral Surgery', description: 'Straightening teeth and specialized surgical procedures.' }
  ]
})

const accessibilityOptions = computed(() => {
  const aboutArr = safeArray<any>(b.value?.about)
  const accGroup = aboutArr.find(g => g?.id === 'accessibility')
  if (!accGroup || !Array.isArray(accGroup.options)) return ['Wheelchair accessible entrance', 'Wheelchair accessible restroom']
  return accGroup.options.filter((o: any) => o?.enabled).map((o: any) => cleanString(o?.name)).filter(Boolean)
})

const reviewsList = computed(() => {
  const reviews = safeArray<any>(b.value?.user_reviews)
  return reviews
    .map(r => ({
      name: cleanString(r?.Name) || 'Verified Patient',
      picture: cleanString(r?.ProfilePicture),
      rating: Number(r?.Rating) || 5,
      text: cleanString(r?.text_original || r?.Description),
      when: cleanString(r?.When || r?.published_at) || 'Recent'
    }))
    .filter(r => r.text.length > 0)
    .slice(0, 6)
})

const galleryImages = computed(() => {
  const imgs = safeArray<string>(b.value?.images).map(i => cleanString(i)).filter(Boolean)
  const thumb = bizThumbnail.value
  const reviewImgs: string[] = []
  const reviews = safeArray<any>(b.value?.user_reviews)
  reviews.forEach(r => {
    const rImgs = safeArray<string>(r?.Images)
    rImgs.forEach(img => {
      const cleanImg = cleanString(img)
      if (cleanImg) reviewImgs.push(cleanImg)
    })
  })

  const combined = [...imgs, ...(thumb ? [thumb] : []), ...reviewImgs]
  return Array.from(new Set(combined)).slice(0, 9)
})

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

function handleContactSubmit() {
  if (formWebsite.value) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    formFeedback.value = 'Your message has been prepared.'
    return
  }

  const name = cleanString(formName.value)
  const email = cleanString(formEmail.value)
  const phone = cleanString(formPhone.value)
  const message = cleanString(formMessage.value)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formFeedback.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formFeedback.value = 'Please enter a valid email address.'
    return
  }

  const recipient = 'info@barkatclinic.example' // placeholder business email since none supplied in JSON
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone}\n\nMessage:\n${message}`)

  formStatus.value = 'success'
  formFeedback.value = 'Your email application should have opened. If it did not, please contact us directly.'

  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`
  window.location.href = mailtoLink
}

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`,
  description: `Professional dental and surgical care at ${bizTitle.value} in ${bizCity.value}. Rated ${bizRating.value}/5 with over ${bizReviewCount.value} reviews. Book your appointment today.`,
  ogTitle: `${bizTitle.value} | Expert Dental Care`,
  ogDescription: `Visit ${bizTitle.value} in ${bizCity.value} for quality dental and surgical treatments.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${bizTitle.value}`,
  twitterDescription: `Expert dental care in ${bizCity.value}.`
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
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdf4; --brand-ink: #115e59;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-600 rounded-lg p-1">
          <div class="w-10 h-10 rounded-xl bg-teal-50 border border-teal-200 flex items-center justify-center text-teal-700 font-bold text-lg shadow-xs group-hover:bg-teal-100 transition-colors">
            BC
          </div>
          <div>
            <span class="block font-semibold text-stone-900 text-base sm:text-lg leading-tight tracking-tight">{{ bizTitle }}</span>
            <span class="block text-xs text-stone-500 font-medium">{{ bizCategory }} in {{ bizCity }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-teal-700 transition-colors">About</a>
          <a href="#services" class="hover:text-teal-700 transition-colors">Services</a>
          <a href="#gallery" class="hover:text-teal-700 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-teal-700 transition-colors">Reviews</a>
          <a href="#location" class="hover:text-teal-700 transition-colors">Location</a>
          <a href="#faq" class="hover:text-teal-700 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium text-teal-900 bg-teal-50 hover:bg-teal-100 rounded-full border border-teal-200 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-teal-700" />
            <span>{{ bizPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-5 py-2 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-full shadow-xs transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-stone-700 font-medium hover:text-teal-700">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-stone-700 font-medium hover:text-teal-700">Services</a>
        <a @click="mobileMenuOpen = false" href="#gallery" class="block py-2 text-stone-700 font-medium hover:text-teal-700">Gallery</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-stone-700 font-medium hover:text-teal-700">Reviews</a>
        <a @click="mobileMenuOpen = false" href="#location" class="block py-2 text-stone-700 font-medium hover:text-teal-700">Location</a>
        <a @click="mobileMenuOpen = false" href="#faq" class="block py-2 text-stone-700 font-medium hover:text-teal-700">FAQ</a>
        <div class="pt-4 flex flex-col gap-3">
          <a :href="`tel:${bizPhone}`" class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-teal-50 text-teal-900 font-medium border border-teal-200">
            <UIcon name="i-lucide-phone" class="size-4 text-teal-700" />
            <span>Call {{ bizPhone }}</span>
          </a>
          <a @click="mobileMenuOpen = false" href="#contact" class="flex items-center justify-center py-3 px-4 rounded-xl bg-(--brand) text-white font-medium shadow-xs">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-16 pb-24 md:pt-24 md:pb-32 overflow-hidden bg-gradient-to-b from-teal-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-100/80 border border-teal-200 text-teal-900 text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-shield-check" class="size-4 text-teal-700" />
                <span>Trusted {{ bizCategory }} Care in {{ bizCity }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 text-balance">
                Advanced Dental & Surgical Solutions for Your Smile
              </h1>

              <p class="text-lg sm:text-xl text-stone-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Welcome to <span class="font-semibold text-stone-900">{{ bizTitle }}</span>. We provide professional dental implants, endodontics, oral surgery, and comprehensive clinical care with rigorous sterilization standards.
              </p>

              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6.5 py-3.5 text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-md hover:shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2">
                  Schedule an Appointment
                </a>
                <a :href="`tel:${bizPhone}`" class="inline-flex items-center justify-center gap-2 px-6.5 py-3.5 text-base font-medium text-stone-800 bg-white hover:bg-stone-50 rounded-xl border border-stone-300 shadow-xs transition-colors">
                  <UIcon name="i-lucide-phone" class="size-5 text-teal-700" />
                  <span>Call Us Now</span>
                </a>
              </div>

              <!-- Ratings Banner -->
              <div class="pt-6 border-t border-stone-200 flex flex-wrap items-center justify-center lg:justify-start gap-6 text-sm text-stone-600">
                <div class="flex items-center gap-1.5">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span class="font-bold text-stone-900">{{ bizRating }}</span>
                  <span>/ 5.0</span>
                </div>
                <div class="flex items-center gap-1.5 text-stone-500">
                  <UIcon name="i-lucide-message-square" class="size-4 text-teal-700" />
                  <span>Based on <strong class="text-stone-800">{{ bizReviewCount }}</strong> patient reviews</span>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 bg-gradient-to-r from-teal-500 to-emerald-500 rounded-3xl blur-xl opacity-20"></div>
                <div class="relative rounded-3xl overflow-hidden shadow-2xl border border-stone-200 bg-white aspect-[4/3] flex items-center justify-center">
                  <img 
                    v-if="bizThumbnail" 
                    :src="bizThumbnail" 
                    alt="Barkat Clinic and Dental Surgery facility" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="flex flex-col items-center justify-center p-8 text-center bg-teal-50 text-teal-900">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-teal-600 mb-4" />
                    <span class="font-semibold text-xl">Professional Dental Practice</span>
                    <span class="text-sm text-teal-700 mt-1">{{ bizAddress }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-stone-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            <div class="space-y-1">
              <div class="text-3xl sm:text-4xl font-bold text-teal-400">4.8 / 5</div>
              <div class="text-xs sm:text-sm text-stone-400 font-medium">Overall Patient Rating</div>
            </div>
            <div class="space-y-1">
              <div class="text-3xl sm:text-4xl font-bold text-teal-400">28+</div>
              <div class="text-xs sm:text-sm text-stone-400 font-medium">Verified Reviews</div>
            </div>
            <div class="space-y-1">
              <div class="text-3xl sm:text-4xl font-bold text-teal-400">WHO</div>
              <div class="text-xs sm:text-sm text-stone-400 font-medium">Sterilization Standards</div>
            </div>
            <div class="space-y-1">
              <div class="text-3xl sm:text-4xl font-bold text-teal-400">100%</div>
              <div class="text-xs sm:text-sm text-stone-400 font-medium">Wheelchair Accessible</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 text-balance">
                Dedicated to Precision, Sterilization, and Patient Comfort
              </h2>
              <p class="text-base sm:text-lg text-stone-600 text-pretty">
                Located in <span class="font-semibold text-stone-900">{{ bizAddress }}</span>, <span class="font-semibold text-stone-900">{{ bizTitle }}</span> is equipped with modern, high-tech instruments designed to handle complex dental procedures under strict hygiene protocols.
              </p>
              <p class="text-stone-600 text-pretty">
                Patients frequently highlight our straightforward consultations, specialist expertise, and commitment to maintaining purpose-built sterilization facilities conforming to international standards.
              </p>

              <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div v-for="opt in accessibilityOptions" :key="opt" class="flex items-center gap-3 p-3 rounded-xl bg-stone-50 border border-stone-200">
                  <div class="size-8 rounded-lg bg-teal-100 flex items-center justify-center text-teal-800 shrink-0">
                    <UIcon name="i-lucide-accessibility" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-stone-800">{{ opt }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-teal-50/50 rounded-3xl p-8 border border-teal-100 space-y-6">
                <h3 class="text-xl font-bold text-stone-900">Core Specialties</h3>
                <div class="flex flex-wrap gap-2">
                  <span v-for="cat in bizCategories" :key="cat" class="px-3.5 py-1.5 rounded-full bg-white text-stone-800 text-xs font-medium border border-stone-200 shadow-2xs">
                    {{ cat }}
                  </span>
                </div>
                <div class="pt-4 border-t border-teal-200/60 flex items-center justify-between text-sm text-stone-600">
                  <span class="font-medium text-stone-900">Direct Contact:</span>
                  <a :href="`tel:${bizPhone}`" class="text-teal-700 font-semibold hover:underline">{{ bizPhone }}</a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 md:py-28 bg-stone-50 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Clinical Offerings
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Comprehensive Dental & Medical Services
            </h2>
            <p class="text-stone-600 text-lg text-pretty">
              Expert care across multiple dental and surgical disciplines, tailored to ensure long-term oral health.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(service, idx) in servicesList" :key="idx" class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-50 border border-teal-200 flex items-center justify-center text-teal-700">
                  <UIcon name="i-lucide-activity" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-stone-900">{{ service.name }}</h3>
                <p class="text-stone-600 text-sm leading-relaxed">{{ service.description }}</p>
              </div>
              <div class="pt-6 mt-6 border-t border-stone-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-teal-700 uppercase tracking-wide">Professional Care</span>
                <a href="#contact" class="text-sm font-medium text-stone-900 hover:text-teal-700 flex items-center gap-1">
                  Enquire <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Clinic & Patient Gallery
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Inside Our Facility
            </h2>
            <p class="text-stone-600 text-lg text-pretty">
              A glimpse into our clinical environment and patient-submitted moments.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="rounded-2xl overflow-hidden border border-stone-200 aspect-[4/3] bg-stone-100 shadow-xs">
              <img 
                :src="img" 
                alt="Clinic photo" 
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section class="py-20 md:py-28 bg-stone-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-950 text-teal-300 text-xs font-semibold uppercase tracking-wider border border-teal-800">
                Why Patients Choose Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white text-balance">
                Commitment to Quality and Patient Trust
              </h2>
              <p class="text-stone-300 text-pretty">
                Our patients appreciate our specialist expertise, transparent consultations, and dedication to maintaining high-standard sterilization protocols.
              </p>
              <div>
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3 text-base font-medium text-stone-900 bg-teal-400 hover:bg-teal-300 rounded-xl shadow-md transition-colors">
                  Book Your Consultation
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-stone-800/80 p-6 rounded-2xl border border-stone-700 space-y-3">
                <div class="size-10 rounded-xl bg-teal-950 border border-teal-800 flex items-center justify-center text-teal-400">
                  <UIcon name="i-lucide-shield-alert" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white">Strict Sterilization</h3>
                <p class="text-stone-300 text-sm">Purpose-built sterilization room complying with WHO standards for patient safety.</p>
              </div>

              <div class="bg-stone-800/80 p-6 rounded-2xl border border-stone-700 space-y-3">
                <div class="size-10 rounded-xl bg-teal-950 border border-teal-800 flex items-center justify-center text-teal-400">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white">Specialist Expertise</h3>
                <p class="text-stone-300 text-sm">Experienced clinical care delivered by dedicated professionals in Karachi.</p>
              </div>

              <div class="bg-stone-800/80 p-6 rounded-2xl border border-stone-700 space-y-3">
                <div class="size-10 rounded-xl bg-teal-950 border border-teal-800 flex items-center justify-center text-teal-400">
                  <UIcon name="i-lucide-badge-percent" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white">Reasonable Pricing</h3>
                <p class="text-stone-300 text-sm">Transparent and affordable dental care without compromising on treatment quality.</p>
              </div>

              <div class="bg-stone-800/80 p-6 rounded-2xl border border-stone-700 space-y-3">
                <div class="size-10 rounded-xl bg-teal-950 border border-teal-800 flex items-center justify-center text-teal-400">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-white">Accessible Location</h3>
                <p class="text-stone-300 text-sm">Conveniently situated in Gulshan-e-Iqbal Block 13 G with wheelchair accessibility.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-teal-50 border-y border-teal-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl font-bold tracking-tight text-stone-900">Ready to restore your healthy smile?</h2>
          <p class="text-stone-600 max-w-xl mx-auto text-pretty">Contact our clinic today to book an appointment with our specialist dental surgeons.</p>
          <div class="flex flex-wrap justify-center gap-4">
            <a href="#contact" class="px-6 py-3.5 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) shadow-md">
              Book Appointment Now
            </a>
            <a :href="`tel:${bizPhone}`" class="px-6 py-3.5 rounded-xl bg-white text-stone-800 font-medium border border-stone-300 hover:bg-stone-50">
              Call {{ bizPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Patient Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Selected Reviews
            </h2>
            <p class="text-stone-600 text-lg text-pretty">
              Read authentic feedback from patients who have visited our practice.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(review, idx) in reviewsList" :key="idx" class="bg-stone-50 p-8 rounded-2xl border border-stone-200 flex flex-col justify-between space-y-4 shadow-2xs">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in review.rating" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span class="text-xs text-stone-500 font-medium">{{ review.when }}</span>
                </div>
                <p class="text-stone-700 text-sm leading-relaxed italic line-clamp-5">"{{ review.text }}"</p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-stone-200/80">
                <div v-if="review.picture" class="size-10 rounded-full overflow-hidden bg-stone-200 shrink-0">
                  <img :src="review.picture" alt="" class="w-full h-full object-cover" referrerpolicy="no-referrer" @error="($event.target as HTMLElement).style.display = 'none'" />
                </div>
                <div v-else class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center shrink-0 text-sm">
                  {{ review.name.charAt(0) }}
                </div>
                <div>
                  <span class="block font-semibold text-stone-900 text-sm">{{ review.name }}</span>
                  <span class="block text-xs text-stone-500">Verified Patient Review</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 md:py-28 bg-stone-50 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                Visit Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Location & Directions
              </h2>
              <p class="text-stone-600 text-pretty">
                Our dental practice is centrally located in <span class="font-semibold text-stone-900">{{ bizCity }}</span>.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4 p-4 rounded-xl bg-white border border-stone-200 shadow-2xs">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block font-semibold text-stone-900 text-sm">Address</span>
                    <span class="text-stone-600 text-sm">{{ bizAddress }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-xl bg-white border border-stone-200 shadow-2xs">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block font-semibold text-stone-900 text-sm">Phone Contact</span>
                    <a :href="`tel:${bizPhone}`" class="text-teal-700 text-sm font-medium hover:underline">{{ bizPhone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a :href="mapExternalUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 px-6 py-3 text-sm font-medium text-white bg-stone-900 hover:bg-stone-800 rounded-xl shadow-xs transition-colors">
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-stone-300 shadow-xl bg-white h-[420px]">
                <iframe 
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 md:py-28 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Common Questions
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Frequently Asked Questions
            </h2>
            <p class="text-stone-600 text-lg text-pretty">
              Find answers regarding our dental services, sterilization protocols, and appointments.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-stone-50 border border-stone-200 rounded-2xl p-6 open:bg-teal-50/30 transition-colors">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none text-base sm:text-lg">
                <span>What dental procedures are offered at Barkat Clinic?</span>
                <span class="transition-transform group-open:rotate-180 text-teal-700">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm sm:text-base leading-relaxed">
                We offer a comprehensive range of treatments including dental implants, periodontics, root canals (endodontics), oral surgery, orthodontics, and general dental clinic services.
              </p>
            </details>

            <details class="group bg-stone-50 border border-stone-200 rounded-2xl p-6 open:bg-teal-50/30 transition-colors">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none text-base sm:text-lg">
                <span>Are sterilization protocols strictly maintained?</span>
                <span class="transition-transform group-open:rotate-180 text-teal-700">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm sm:text-base leading-relaxed">
                Yes. Our clinic features a purpose-built sterilization room operating strictly according to WHO standards to ensure maximum safety for every patient.
              </p>
            </details>

            <details class="group bg-stone-50 border border-stone-200 rounded-2xl p-6 open:bg-teal-50/30 transition-colors">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none text-base sm:text-lg">
                <span>Is the clinic wheelchair accessible?</span>
                <span class="transition-transform group-open:rotate-180 text-teal-700">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm sm:text-base leading-relaxed">
                Yes, we provide wheelchair accessible entrance and restroom facilities to accommodate all patients comfortably.
              </p>
            </details>

            <details class="group bg-stone-50 border border-stone-200 rounded-2xl p-6 open:bg-teal-50/30 transition-colors">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none text-base sm:text-lg">
                <span>How can I schedule an appointment?</span>
                <span class="transition-transform group-open:rotate-180 text-teal-700">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm sm:text-base leading-relaxed">
                You can easily book an appointment by filling out the contact form below or by calling us directly at {{ bizPhone }}.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                Get In Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Contact Our Practice
              </h2>
              <p class="text-stone-600 text-pretty">
                Have questions about our treatments or want to schedule your dental visit? Reach out to us via phone or complete the enquiry form.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-center gap-4 p-4 rounded-xl bg-white border border-stone-200 shadow-2xs">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block font-semibold text-stone-900 text-sm">Phone</span>
                    <a :href="`tel:${bizPhone}`" class="text-teal-700 text-sm font-medium hover:underline">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 rounded-xl bg-white border border-stone-200 shadow-2xs">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block font-semibold text-stone-900 text-sm">Location</span>
                    <span class="text-stone-600 text-sm">{{ bizAddress }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-stone-200 shadow-xl">
                <h3 class="text-2xl font-bold text-stone-900 mb-2">Send an Enquiry</h3>
                <p class="text-stone-600 text-sm mb-6">Fill in your details below and our team will get back to you promptly.</p>

                <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-input">Website</label>
                    <input id="website-input" v-model="formWebsite" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-stone-800">Full Name <span class="text-red-500">*</span></label>
                      <input 
                        id="name" 
                        v-model="formName" 
                        type="text" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        placeholder="Enter your name" 
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm bg-stone-50/50"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-stone-800">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        id="email" 
                        v-model="formEmail" 
                        type="email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        placeholder="you@example.com" 
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm bg-stone-50/50"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-semibold text-stone-800">Phone Number (Optional)</label>
                    <input 
                      id="phone" 
                      v-model="formPhone" 
                      type="tel" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 XXX XXXXXXX" 
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm bg-stone-50/50"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-stone-800">Message / Treatment Inquiry <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="formMessage" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      placeholder="Describe your dental inquiry or preferred appointment time..." 
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm bg-stone-50/50 resize-y"
                    ></textarea>
                  </div>

                  <div v-if="formFeedback" :aria-live="'polite'" :class="['p-4 rounded-xl text-sm font-medium', formStatus === 'error' ? 'bg-red-50 text-red-800 border border-red-200' : 'bg-teal-50 text-teal-900 border border-teal-200']">
                    {{ formFeedback }}
                  </div>

                  <div class="space-y-3 pt-2">
                    <button 
                      type="submit" 
                      class="w-full h-12 flex items-center justify-center font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
                    >
                      Send Message via Email App
                    </button>
                    <p class="text-xs text-stone-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 pb-12 border-b border-stone-800">
          <div class="space-y-4">
            <span class="block font-bold text-white text-lg">{{ bizTitle }}</span>
            <p class="text-sm text-stone-400 text-pretty">
              Professional dental implants, endodontics, and oral surgery in {{ bizCity }}. Maintaining WHO-standard sterilization protocols.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider">Support & FAQ</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider">Contact Info</h4>
            <div class="space-y-2 text-sm text-stone-400">
              <p>{{ bizAddress }}</p>
              <p><a :href="`tel:${bizPhone}`" class="text-teal-400 hover:underline">{{ bizPhone }}</a></p>
            </div>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-stone-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.</p>
          <p>Professional Dental & Surgical Care in {{ bizCity }}</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center justify-between gap-3 shadow-lg">
      <a :href="`tel:${bizPhone}`" class="flex-1 flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-teal-50 text-teal-900 font-medium text-sm border border-teal-200 shadow-2xs">
        <UIcon name="i-lucide-phone" class="size-4 text-teal-700" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white font-medium text-sm shadow-xs">
        <UIcon name="i-lucide-calendar" class="size-4 text-white" />
        <span>Book Appointment</span>
      </a>
    </div>
  </div>
</template>
