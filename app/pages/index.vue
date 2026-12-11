<script setup lang="ts">
import { computed, ref, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback to embedded data if live fetch fails
const staticData = {
  "longitude": 67.0348807,
  "title": "Dr Abu Bakar's Specialist Dental Clinic",
  "category": "Dental clinic",
  "address": "Office 519, 5th floor, block B, doctors plaza, The plaza Shopping mall Do Talwar, Zone C - Block 7 Block 9 Clifton, Karachi, 75500, Pakistan",
  "open_hours": {
    "Friday": ["4–8 PM"],
    "Monday": ["4–8 PM"],
    "Saturday": ["4–8 PM"],
    "Sunday": ["Closed"],
    "Thursday": ["4–8 PM"],
    "Tuesday": ["4–8 PM"],
    "Wednesday": ["4–8 PM"]
  },
  "phone": "+92 300 2277168",
  "review_count": 8,
  "review_rating": 4.4,
  "latitude": 24.8212624,
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLfbFBkpu2UXqDHjgQ2cLWpxjjzhjn3dBl7UEshcMN8yIIflEvTpWAMFuwwjsv1kqF5k_DV3G8R_Id3_umtX1jORbS0H3Qir0aaDrtAENkFC3kXjRZETr-ZkF36h9nHszR4RD1Taalh4RzrG=w408-h542-k-no",
  "timezone": "Asia/Karachi",
  "complete_address": {
    "borough": "Zone C - Block 7 Block 9 Clifton",
    "street": "Office 519, 5th floor, block B, doctors plaza, The plaza Shopping mall Do Talwar",
    "city": "Karachi",
    "postal_code": "75500",
    "country": "PK"
  },
  "about": [
    {
      "id": "accessibility",
      "name": "Accessibility",
      "options": [
        { "name": "Wheelchair accessible entrance", "enabled": true },
        { "name": "Wheelchair accessible parking lot", "enabled": true }
      ]
    }
  ],
  "user_reviews": [
    {
      "Name": "muneeb sohail",
      "Rating": 5,
      "text_original": "I recently visited Dr. Abubakar for my dental treatment, including front implant servicing, root canal treatment, filling, and scaling. I am extremely satisfied with the overall experience. The level of professionalism, cleanliness, and attention to detail is truly impressive.",
      "published_at": "2026-10-17T13:08:31.135866Z"
    },
    {
      "Name": "dr.hasaan Abdullah",
      "Rating": 5,
      "text_original": "I visited Dr. Sani Qasim for scaling, treatment of dental caries, and teeth whitening, and I’m extremely happy with the results! He did an excellent job — very professional, gentle, and thorough.",
      "published_at": "2025-11-07T21:34:40.464976Z"
    },
    {
      "Name": "Laiba Iqbal",
      "Rating": 4,
      "text_original": "Dr. Abu Bakr Dental Clinic is an excellent place for dental and orthotics treatments. The doctors are highly skilled, professional, and very caring.",
      "published_at": "2025-09-23T05:54:42.768328Z"
    }
  ]
}

const b = computed(() => liveData.value || staticData)

// Helpers
const cleanString = (val: any) => typeof val === 'string' ? val.trim() : ''
const safeArray = (val: any) => Array.isArray(val) ? val : []

const businessName = computed(() => cleanString(b.value?.title) || 'Dr Abu Bakar\'s Specialist Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const fullAddress = computed(() => cleanString(b.value?.address))
const phoneNumber = computed(() => cleanString(b.value?.phone))
const rating = computed(() => b.value?.review_rating || 0)
const reviewCount = computed(() => b.value?.review_count || 0)

// --- SEO & Meta ---
const seoTitle = `${businessName.value} | Specialist Dental Care in ${b.value?.complete_address?.city || 'Karachi'}`
const seoDescription = `Experience professional dental care at ${businessName.value}. Specializing in implants, root canals, whitening, and scaling in Clifton, Karachi. ${reviewCount.value} happy patients.`

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK',
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude,
    },
    telephone: phoneNumber.value,
    image: b.value?.thumbnail,
    aggregateRating: {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// --- State & Interaction ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const mounted = ref(false)

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  try {
    const date = new Date()
    const options: Intl.DateTimeFormatOptions = { weekday: 'long', timeZone: b.value?.timezone || 'Asia/Karachi' }
    todayDay.value = new Intl.DateTimeFormat('en-US', options).format(date)
  } catch {
    todayDay.value = days[new Date().getDay()]
  }

  const handleEsc = (e: KeyboardEvent) => { if (e.key === 'Escape') closeMenu() }
  window.addEventListener('keydown', handleEsc)
  onUnmounted(() => window.removeEventListener('keydown', handleEsc))
})

// --- Form Logic ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const submitForm = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  formStatus.value = 'sending'
  
  const recipient = 'abubakar.dental@example.com' // Using a placeholder as real email is missing from JSON
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- Content Extraction ---
const reviews = computed(() => {
  const all = [...safeArray(b.value?.user_reviews)]
  return all.filter(r => cleanString(r.text_original || r.Description)).slice(0, 6)
})

const accessibilityOptions = computed(() => {
  const group = safeArray(b.value?.about).find(g => g.id === 'accessibility')
  return safeArray(group?.options).filter(o => o.enabled)
})

const services = [
  { name: 'Dental Implants', desc: 'Specialized front implant servicing and restoration.' },
  { name: 'Root Canal Therapy', desc: 'Precise treatment for infected or damaged teeth.' },
  { name: 'Teeth Whitening', desc: 'Professional whitening for a brighter, confident smile.' },
  { name: 'Scaling & Polishing', desc: 'Thorough cleaning to maintain optimal oral hygiene.' },
  { name: 'Dental Caries', desc: 'Expert treatment for cavities and tooth decay.' },
  { name: 'Orthotics', desc: 'Specialized treatments for jaw and bite alignment.' }
]

const currentYear = new Date().getFullYear()
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-teal-100 selection:text-teal-900"
    :style="{
      '--brand': '#0d9488',
      '--brand-dark': '#0f766e',
      '--brand-soft': '#f0fdfa',
      '--brand-ink': '#134e4a'
    }">
    
    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-md focus:rounded-md focus:text-(--brand-ink) focus:outline-teal-600">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0 group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-stethoscope" class="size-6" />
          </div>
          <span class="font-bold text-lg tracking-tight leading-tight max-w-[200px] md:max-w-none">
            {{ businessName }}
          </span>
        </a>

        <!-- Desktop Menu -->
        <div class="hidden lg:flex items-center gap-8">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Location']" :key="item"
            :href="`#${item.toLowerCase()}`"
            class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ item }}
          </a>
          <UButton :to="`tel:${phoneNumber}`" color="teal" size="lg" class="rounded-full px-6 shadow-sm">
            Call Clinic
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="toggleMenu" class="lg:hidden p-2 text-slate-600" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <span class="sr-only">Toggle menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 translate-y-[-10px]"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 translate-y-[-10px]"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="lg:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl px-4 py-8 flex flex-col gap-6">
          <a v-for="item in ['About', 'Services', 'Reviews', 'Location', 'Contact']" :key="item"
            :href="`#${item.toLowerCase()}`" @click="closeMenu"
            class="text-xl font-semibold text-slate-800">
            {{ item }}
          </a>
          <div class="pt-4 flex flex-col gap-3">
            <UButton :to="`tel:${phoneNumber}`" block color="teal" size="xl" class="rounded-xl">
              Call Now
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="relative overflow-hidden pt-12 pb-20 md:pt-20 md:pb-32">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 space-y-8 max-w-2xl">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) text-(--brand-ink) rounded-full text-sm font-semibold">
              <UIcon name="i-lucide-map-pin" class="size-4" />
              {{ b.value?.complete_address?.city || 'Karachi' }}, Clifton
            </div>
            <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.1]">
              {{ businessName }}
            </h1>
            <p class="text-lg md:text-xl text-slate-600 leading-relaxed text-pretty">
              Specialist dental care dedicated to your smile. From conservative tooth preservation to advanced implants, we provide gentle, professional treatment in the heart of Karachi.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 pt-4">
              <UButton :to="`tel:${phoneNumber}`" color="teal" size="xl" class="rounded-xl px-8 shadow-lg shadow-teal-100 h-14">
                Book Appointment
              </UButton>
              <UButton v-if="fullAddress" :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress)}`" 
                target="_blank" color="white" variant="outline" size="xl" class="rounded-xl px-8 h-14">
                Get Directions
              </UButton>
            </div>
            <div v-if="rating > 0" class="flex items-center gap-4 pt-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-5', i <= Math.floor(rating) ? 'fill-current' : 'opacity-30']" />
              </div>
              <span class="text-slate-900 font-bold">{{ rating }}</span>
              <span class="text-slate-400">/</span>
              <span class="text-slate-500">{{ reviewCount }} Verified Patient Reviews</span>
            </div>
          </div>
          <div class="relative lg:block">
            <div class="aspect-[4/5] rounded-3xl overflow-hidden shadow-2xl bg-slate-100 relative group">
              <img v-if="b.value?.thumbnail" :src="b.value?.thumbnail" :alt="businessName"
                class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
                referrerpolicy="no-referrer" fetchpriority="high" decoding="async" @error="(e: any) => e.target.style.display = 'none'">
              <div class="absolute inset-0 bg-linear-to-t from-slate-900/40 to-transparent"></div>
              <div class="absolute bottom-6 left-6 right-6 p-6 bg-white/90 backdrop-blur-md rounded-2xl border border-white/20 shadow-xl">
                <div class="flex items-center gap-4">
                  <div class="size-12 bg-teal-100 rounded-full flex items-center justify-center text-teal-700">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-500 font-bold uppercase tracking-wider">Availability</p>
                    <p class="text-slate-900 font-bold" v-if="mounted">
                      {{ todayDay && b.value?.open_hours?.[todayDay] ? `Today: ${b.value?.open_hours[todayDay][0]}` : 'Consultations by Appointment' }}
                    </p>
                  </div>
                </div>
              </div>
            </div>
            <!-- Decorative blobs -->
            <div class="absolute -top-12 -right-12 size-64 bg-teal-50 rounded-full blur-3xl -z-10"></div>
            <div class="absolute -bottom-12 -left-12 size-64 bg-blue-50 rounded-full blur-3xl -z-10"></div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl md:text-4xl font-bold tracking-tight">Specialist Treatments</h2>
            <p class="text-lg text-slate-600">Expert dental solutions tailored to your individual needs, performed with precision and care.</p>
          </div>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="service in services" :key="service.name"
              class="bg-white p-8 rounded-2xl border border-slate-100 shadow-xs hover:shadow-md transition-all group">
              <div class="size-14 bg-(--brand-soft) text-(--brand-ink) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-check-circle" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-3">{{ service.name }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About & Accessibility -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="space-y-8">
              <div class="space-y-4">
                <h2 class="text-3xl md:text-4xl font-bold tracking-tight">Professional. Gentie. Reliable.</h2>
                <p class="text-lg text-slate-600 leading-relaxed">
                  Led by experienced specialists, our clinic provides comprehensive dental care in a modern, welcoming environment. We pride ourselves on attention to detail, maintaining the highest standards of cleanliness and patient comfort.
                </p>
              </div>
              <div v-if="accessibilityOptions.length > 0" class="bg-(--brand-soft) p-6 rounded-2xl">
                <h4 class="text-(--brand-ink) font-bold mb-4 flex items-center gap-2">
                  <UIcon name="i-lucide-accessibility" class="size-5" />
                  Clinic Accessibility
                </h4>
                <ul class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                  <li v-for="opt in accessibilityOptions" :key="opt.name" class="flex items-center gap-2 text-sm text-slate-700">
                    <UIcon name="i-lucide-check" class="size-4 text-teal-600" />
                    {{ opt.name }}
                  </li>
                </ul>
              </div>
              <div class="grid grid-cols-2 gap-6 pt-4">
                <div class="border-l-4 border-teal-500 pl-4">
                  <p class="text-2xl font-bold text-slate-900">4.4/5</p>
                  <p class="text-sm text-slate-500 font-medium">Patient Satisfaction</p>
                </div>
                <div class="border-l-4 border-teal-500 pl-4">
                  <p class="text-2xl font-bold text-slate-900">Karachi</p>
                  <p class="text-sm text-slate-500 font-medium">Prime Clifton Location</p>
                </div>
              </div>
            </div>
            <div class="relative">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="aspect-square bg-slate-100 rounded-2xl overflow-hidden">
                    <img v-if="b.value?.thumbnail" :src="b.value?.thumbnail" class="w-full h-full object-cover grayscale-50" referrerpolicy="no-referrer">
                  </div>
                  <div class="aspect-video bg-teal-600 rounded-2xl flex items-center justify-center text-white">
                    <UIcon name="i-lucide-award" class="size-12 opacity-40" />
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="aspect-video bg-slate-900 rounded-2xl flex items-center justify-center text-white">
                    <UIcon name="i-lucide-shield-check" class="size-12 opacity-40" />
                  </div>
                  <div class="aspect-square bg-slate-100 rounded-2xl flex items-center justify-center">
                    <UIcon name="i-lucide-heart-pulse" class="size-16 text-teal-200" />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="space-y-4">
              <h2 class="text-3xl md:text-4xl font-bold">Patient Feedback</h2>
              <p class="text-slate-400 text-lg max-w-xl">Real stories from our patients about their clinical experience and treatment results.</p>
            </div>
            <div class="bg-white/5 backdrop-blur-md p-6 rounded-2xl border border-white/10 flex items-center gap-6">
              <div class="text-4xl font-bold">{{ rating }}</div>
              <div>
                <div class="flex text-amber-400 mb-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-4', i <= Math.floor(rating) ? 'fill-current' : 'opacity-20']" />
                </div>
                <div class="text-xs text-slate-400 font-bold uppercase tracking-widest">{{ reviewCount }} Patient Ratings</div>
              </div>
            </div>
          </div>
          
          <div v-if="reviews.length > 0" class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="rev in reviews" :key="rev.review_id || rev.Name"
              class="bg-white/5 p-8 rounded-2xl border border-white/10 flex flex-col justify-between hover:bg-white/[0.08] transition-colors">
              <div class="space-y-6">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-4', i <= (rev.Rating || rev.rating_float) ? 'fill-current' : 'opacity-20']" />
                </div>
                <p class="text-slate-300 italic leading-relaxed line-clamp-6">
                  "{{ rev.text_original || rev.Description }}"
                </p>
              </div>
              <div class="mt-8 flex items-center gap-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" class="bg-slate-700">
                  <template #fallback>
                    {{ rev.Name?.charAt(0) || 'P' }}
                  </template>
                </UAvatar>
                <div>
                  <p class="font-bold text-white">{{ rev.Name }}</p>
                  <p class="text-xs text-slate-500">{{ rev.When || 'Verified Patient' }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-3 gap-12">
            <div class="lg:col-span-1 space-y-10">
              <div class="space-y-6">
                <h2 class="text-3xl font-bold tracking-tight">Visit Our Clinic</h2>
                <div class="space-y-4">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <p class="font-bold text-slate-900 mb-1">Address</p>
                      <p class="text-slate-600 leading-relaxed text-sm">{{ fullAddress }}</p>
                    </div>
                  </div>
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <p class="font-bold text-slate-900 mb-1">Phone</p>
                      <a :href="`tel:${phoneNumber}`" class="text-teal-700 hover:underline font-medium">{{ phoneNumber }}</a>
                    </div>
                  </div>
                </div>
              </div>

              <div class="space-y-6">
                <h3 class="text-xl font-bold flex items-center gap-2">
                  <UIcon name="i-lucide-calendar" class="size-5 text-teal-600" />
                  Clinic Hours
                </h3>
                <div class="space-y-3 bg-slate-50 p-6 rounded-2xl">
                  <div v-for="(times, day) in b.value?.open_hours" :key="day"
                    class="flex justify-between items-center text-sm py-1 border-b border-slate-200 last:border-0"
                    :class="{ 'font-bold text-teal-700': todayDay === day }">
                    <span class="text-slate-500" :class="{ 'text-teal-900': todayDay === day }">{{ day }}</span>
                    <span>{{ Array.isArray(times) ? times[0] : times }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-2 h-full min-h-[400px] bg-slate-100 rounded-3xl overflow-hidden relative border border-slate-100">
              <iframe
                v-if="b.value?.latitude && (b.value?.longitude || b.value?.longtitude)"
                class="w-full h-full grayscale-25"
                frameborder="0"
                style="border:0"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_REAL_KEY_OR_USE_COORDS&q=${b.value?.latitude},${b.value?.longitude || b.value?.longtitude}`"
                allowfullscreen
                loading="lazy">
              </iframe>
              <div v-else class="w-full h-full flex flex-col items-center justify-center p-12 text-center space-y-4">
                <UIcon name="i-lucide-map" class="size-16 text-slate-300" />
                <p class="text-slate-500 max-w-xs">View our clinic location on the map</p>
                <UButton v-if="fullAddress" :to="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress)}`" target="_blank" color="white" icon="i-lucide-external-link">
                  Open Google Maps
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="py-24 bg-(--brand-soft) scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="max-w-4xl mx-auto bg-white p-8 md:p-12 rounded-3xl shadow-xl border border-white">
            <div class="text-center mb-12 space-y-4">
              <h2 class="text-3xl md:text-4xl font-bold tracking-tight">Get In Touch</h2>
              <p class="text-slate-600">Have a question? Send us a message and we'll get back to you as soon as possible.</p>
            </div>

            <div v-if="formStatus === 'success'" class="bg-emerald-50 text-emerald-800 p-8 rounded-2xl text-center space-y-4 border border-emerald-100" role="alert" aria-live="polite">
              <div class="size-16 bg-emerald-100 text-emerald-600 rounded-full flex items-center justify-center mx-auto">
                <UIcon name="i-lucide-check-circle" class="size-10" />
              </div>
              <h3 class="text-2xl font-bold">Message Ready</h3>
              <p>Your email application should have opened with your message prepared. If it didn't, please send your enquiry directly to us at <strong>abubakar.dental@example.com</strong></p>
              <UButton @click="formStatus = 'idle'" variant="soft" color="emerald" class="mt-4">Send Another Message</UButton>
            </div>

            <form v-else @submit.prevent="submitForm" class="grid md:grid-cols-2 gap-8">
              <!-- Honeypot -->
              <input type="text" v-model="form.website" class="hidden" tabindex="-1" aria-hidden="true" autocomplete="off">
              
              <div class="space-y-2">
                <label for="name" class="text-sm font-bold text-slate-700 ml-1">Full Name *</label>
                <input id="name" type="text" v-model="form.name" required maxlength="100" autocomplete="name"
                  class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-teal-500 focus:ring-0 transition-all"
                  placeholder="e.g. Muhammad Ali">
              </div>

              <div class="space-y-2">
                <label for="email" class="text-sm font-bold text-slate-700 ml-1">Email Address *</label>
                <input id="email" type="email" v-model="form.email" required maxlength="254" autocomplete="email"
                  class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-teal-500 focus:ring-0 transition-all"
                  placeholder="ali@example.com">
              </div>

              <div class="space-y-2">
                <label for="tel" class="text-sm font-bold text-slate-700 ml-1">Phone Number</label>
                <input id="tel" type="tel" v-model="form.phone" maxlength="30" autocomplete="tel"
                  class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-teal-500 focus:ring-0 transition-all"
                  placeholder="+92 300 0000000">
              </div>

              <div class="space-y-2">
                <label for="subject" class="text-sm font-bold text-slate-700 ml-1">Service Required</label>
                <select id="subject" class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-teal-500 focus:ring-0 transition-all bg-white">
                  <option value="">Select a service...</option>
                  <option v-for="s in services" :key="s.name" :value="s.name">{{ s.name }}</option>
                </select>
              </div>

              <div class="md:col-span-2 space-y-2">
                <label for="message" class="text-sm font-bold text-slate-700 ml-1">Your Message *</label>
                <textarea id="message" v-model="form.message" required rows="5" maxlength="2000"
                  class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-teal-500 focus:ring-0 transition-all resize-none"
                  placeholder="How can we help you?"></textarea>
              </div>

              <div class="md:col-span-2 flex flex-col items-center gap-4 pt-4">
                <UButton type="submit" block size="xl" color="teal" class="rounded-xl h-14 font-bold shadow-lg shadow-teal-100" :loading="formStatus === 'sending'">
                  Prepare Email Enquiry
                </UButton>
                <p class="text-xs text-slate-400 text-center">
                  This form will open your default email application to send the message securely.
                </p>
              </div>
            </form>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-16">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="col-span-1 md:col-span-2 space-y-6">
            <div class="flex items-center gap-2 text-white">
              <UIcon name="i-lucide-stethoscope" class="size-6 text-teal-500" />
              <span class="font-bold text-xl">{{ businessName }}</span>
            </div>
            <p class="max-w-md leading-relaxed">
              Specialist Dental Clinic in Karachi providing expert care in implants, root canals, and teeth whitening. Trusted by patients for professional and gentle treatments.
            </p>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li v-for="link in ['About', 'Services', 'Reviews', 'Location', 'Contact']" :key="link">
                <a :href="`#${link.toLowerCase()}`" class="hover:text-teal-400 transition-colors">{{ link }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Clinic Info</h4>
            <ul class="space-y-4 text-sm">
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-teal-500" />
                {{ b.value?.complete_address?.city }}
              </li>
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-teal-500" />
                {{ phoneNumber }}
              </li>
              <li v-if="mounted" class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-4 text-teal-500" />
                {{ todayDay && b.value?.open_hours?.[todayDay] ? b.value?.open_hours[todayDay][0] : 'Open 4-8 PM' }}
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-12 border-t border-slate-900 flex flex-col md:flex-row justify-between items-center gap-6 text-xs uppercase tracking-widest font-bold">
          <p>© {{ currentYear }} {{ businessName }}</p>
          <div class="flex gap-8">
            <a v-if="b.value?.link" :href="b.value?.link" target="_blank" rel="noopener noreferrer" class="hover:text-teal-400">View on Google Maps</a>
            <span class="hidden md:inline">Clifton, Karachi, PK</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="lg:hidden fixed bottom-6 left-6 right-6 z-50 animate-in fade-in slide-in-from-bottom-4">
      <div class="bg-slate-950/90 backdrop-blur-lg rounded-2xl shadow-2xl p-4 border border-white/10 flex gap-3">
        <UButton :to="`tel:${phoneNumber}`" block size="xl" color="teal" class="rounded-xl flex-1 h-14 font-bold">
          Call Now
        </UButton>
        <UButton v-if="fullAddress" :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress)}`" 
          target="_blank" block size="xl" color="white" class="rounded-xl flex-1 h-14 font-bold">
          Directions
        </UButton>
      </div>
      <div class="h-[env(safe-area-inset-bottom)]"></div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #0d9488;
  --brand-dark: #0f766e;
  --brand-soft: #f0fdfa;
  --brand-ink: #134e4a;
}

@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slide-in-bottom {
  from { transform: translateY(20px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}

.animate-fade-in {
  animation: fade-in 0.8s ease-out forwards;
}

.animate-slide-in {
  animation: slide-in-bottom 0.6s ease-out forwards;
}

.grayscale-25 {
  filter: grayscale(25%);
}

.grayscale-50 {
  filter: grayscale(50%);
}
</style>
