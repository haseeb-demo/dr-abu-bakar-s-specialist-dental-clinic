<script setup lang="ts">
/**
 * Dr Abu Bakar's Specialist Dental Clinic - Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

// 1. Data Fetching
const { data: info } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Normalization Helpers
const b = computed(() => info.value || {})

function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

const title = computed(() => clean(b.value?.title) || 'Dr Abu Bakar\'s Specialist Dental Clinic')
const phone = computed(() => clean(b.value?.phone))
const category = computed(() => clean(b.value?.category) || 'Dental Clinic')
const rating = computed(() => b.value?.review_rating || 0)
const reviewCount = computed(() => b.value?.review_count || 0)
const address = computed(() => b.value?.complete_address || {})
const fullAddress = computed(() => clean(b.value?.address))
const city = computed(() => clean(address.value?.city) || 'Karachi')

// 3. SEO & Metadata
useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Experience professional dental care at ${title.value}. Specializing in root canals, implants, and scaling in ${city.value}. Trusted by ${reviewCount.value} patients with a ${rating.value} rating.`,
  ogTitle: `${title.value} | ${category.value}`,
  ogDescription: `Professional dental specialist in ${city.value}. Quality treatments including root canals and implants.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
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

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: title.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: clean(address.value?.street),
      addressLocality: city.value,
      postalCode: clean(address.value?.postal_code),
      addressCountry: clean(address.value?.country)
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: phone.value,
    ratingValue: rating.value,
    reviewCount: reviewCount.value,
    priceRange: '$$'
  })
])

// 4. State Management
const isMenuOpen = ref(false)
const today = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.value = true
  today.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

// 5. Contact Form Logic
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (formStatus.value === 'sending') return
  
  // Basic validation
  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) return
  
  formStatus.value = 'sending'
  
  // Honeypot check
  if (form.website) {
    setTimeout(() => { formStatus.value = 'success' }, 500)
    return
  }

  const recipient = 'drabubakarclinic@example.com' // Fallback or extracted
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// 6. Content Processing
const reviews = computed(() => {
  const list = b.value?.user_reviews || []
  return list.filter((r: any) => clean(r.Description) || clean(r.text_original)).slice(0, 6)
})

const hours = computed(() => b.value?.open_hours || {})

const services = [
  { name: 'Dental Implants', desc: 'Expert servicing and placement for missing teeth.', icon: 'i-lucide-award' },
  { name: 'Root Canal Treatment', desc: 'Precise and gentle endodontic procedures.', icon: 'i-lucide-activity' },
  { name: 'Scaling & Polishing', desc: 'Thorough cleaning for optimal gum health.', icon: 'i-lucide-sparkles' },
  { name: 'Teeth Whitening', desc: 'Professional brightening for a radiant smile.', icon: 'i-lucide-smile' },
  { name: 'Fillings & Caries', desc: 'Conservative treatments to save natural teeth.', icon: 'i-lucide-shield-check' }
]

const accessibility = computed(() => {
  const group = b.value?.about?.find((g: any) => g.id === 'accessibility')
  return group?.options?.filter((o: any) => o.enabled) || []
})
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-slate-900 selection:bg-sky-100" 
       style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #075985;">
    
    <!-- Skip to Content -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <div class="flex size-10 items-center justify-center rounded-xl bg-(--brand) text-white shadow-sm">
            <UIcon name="i-lucide-stethoscope" class="size-6" />
          </div>
          <span class="text-lg font-bold tracking-tight text-slate-900 sm:text-xl">{{ title }}</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex md:items-center md:gap-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">
            {{ link.name }}
          </a>
          <UButton :to="`tel:${phone}`" color="primary" class="bg-(--brand) hover:bg-(--brand-dark) px-5">
            Book Appointment
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="flex size-10 items-center justify-center rounded-lg text-slate-600 md:hidden"
                :aria-expanded="isMenuOpen"
                aria-controls="mobile-menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="-translate-y-4 opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="-translate-y-4 opacity-0"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-16 z-30 border-b border-slate-100 bg-white p-4 shadow-xl md:hidden">
          <nav class="flex flex-col gap-4">
            <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="isMenuOpen = false" class="text-base font-medium text-slate-900">
              {{ link.name }}
            </a>
            <UButton :to="`tel:${phone}`" block class="bg-(--brand) hover:bg-(--brand-dark) py-3 text-lg">
              Call Now
            </UButton>
          </nav>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 md:pt-24 md:pb-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-2">
            <div class="relative z-10 text-center lg:text-left">
              <UBadge variant="subtle" class="mb-4 bg-(--brand-soft) text-(--brand-ink) ring-1 ring-(--brand-ink)/10">
                {{ category }} • Karachi
              </UBadge>
              <h1 class="text-4xl font-extrabold tracking-tight text-slate-900 sm:text-5xl lg:text-6xl text-balance">
                Professional Specialist Dental Care in {{ city }}
              </h1>
              <p class="mt-6 text-lg leading-8 text-slate-600 text-pretty">
                Welcome to {{ title }}. We provide specialized treatments including dental implants, root canals, and advanced teeth whitening with precision and patient comfort.
              </p>
              
              <div class="mt-10 flex flex-col items-center justify-center gap-4 sm:flex-row lg:justify-start">
                <UButton :to="`tel:${phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) px-8 h-14 text-lg">
                  Call {{ phone }}
                </UButton>
                <UButton href="#contact" variant="ghost" size="xl" class="text-slate-900 ring-1 ring-slate-200 h-14 px-8 hover:bg-slate-50">
                  Send Message
                </UButton>
              </div>

              <div v-if="rating > 0" class="mt-8 flex items-center justify-center gap-3 lg:justify-start">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-semibold text-slate-900">{{ rating }} / 5.0</span>
                <span class="text-sm text-slate-500">Based on {{ reviewCount }} reviews</span>
              </div>
            </div>

            <div class="relative">
              <div class="aspect-square w-full max-w-lg mx-auto overflow-hidden rounded-3xl bg-slate-100 shadow-2xl">
                <img v-if="b.thumbnail" :src="b.thumbnail" :alt="title" class="size-full object-cover" fetchpriority="high" decoding="async" referrerpolicy="no-referrer" @error="(e: any) => e.target.style.display = 'none'" />
                <div v-else class="flex size-full items-center justify-center bg-linear-to-br from-sky-50 to-indigo-100">
                  <UIcon name="i-lucide-building-2" class="size-24 text-sky-200" />
                </div>
              </div>
              <!-- Floating Decor -->
              <div class="absolute -right-4 -bottom-4 hidden size-32 items-center justify-center rounded-2xl bg-white p-4 shadow-xl sm:flex">
                <UIcon name="i-lucide-shield-check" class="size-16 text-(--brand)" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-slate-50 py-12">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <p class="text-3xl font-bold text-slate-900">{{ reviewCount }}+</p>
              <p class="text-sm text-slate-500">Patients Served</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-slate-900">{{ rating }}</p>
              <p class="text-sm text-slate-500">Avg Rating</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-slate-900">100%</p>
              <p class="text-sm text-slate-500">Expert Care</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-slate-900">6 Days</p>
              <p class="text-sm text-slate-500">Available Weekly</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold text-slate-900">Committed to Your Oral Health</h2>
              <p class="mt-6 text-lg text-slate-600 leading-relaxed">
                Located in the heart of Clifton at The Plaza Shopping Mall, our clinic is a modern facility dedicated to providing high-quality specialist dental care. Our focus is on precision, hygiene, and patient satisfaction.
              </p>
              <p class="mt-4 text-lg text-slate-600 leading-relaxed">
                Whether you're visiting for a routine scaling or a complex root canal procedure, Dr Abu Bakar and his team ensure a comfortable and professional environment.
              </p>
              
              <div v-if="accessibility.length" class="mt-8">
                <h3 class="text-sm font-semibold uppercase tracking-wider text-slate-400">Amenities</h3>
                <ul class="mt-4 flex flex-wrap gap-3">
                  <li v-for="opt in accessibility" :key="opt.name" class="flex items-center gap-2 rounded-full bg-slate-50 px-4 py-2 text-sm text-slate-700 ring-1 ring-slate-200">
                    <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-500" />
                    {{ opt.name }}
                  </li>
                </ul>
              </div>
            </div>
            <div class="grid gap-6 sm:grid-cols-2">
              <div v-for="feat in ['Professionalism', 'Cleanliness', 'Attention to Detail', 'Welcoming Atmosphere']" :key="feat" 
                   class="flex flex-col items-center justify-center rounded-2xl bg-(--brand-soft) p-8 text-center ring-1 ring-(--brand-ink)/5">
                <UIcon name="i-lucide-thumbs-up" class="mb-4 size-8 text-(--brand-ink)" />
                <span class="font-bold text-(--brand-ink)">{{ feat }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 bg-slate-900 py-24 text-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-bold sm:text-4xl">Specialized Dental Services</h2>
            <p class="mt-4 text-slate-400">Comprehensive treatments delivered with clinical excellence.</p>
          </div>
          
          <div class="mt-16 grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="service in services" :key="service.name" class="group rounded-2xl border border-slate-800 bg-slate-800/50 p-8 transition-all hover:border-sky-500/50 hover:bg-slate-800">
              <div class="mb-6 flex size-12 items-center justify-center rounded-xl bg-sky-500/10 text-sky-400 ring-1 ring-sky-500/20 group-hover:bg-sky-500 group-hover:text-white">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold">{{ service.name }}</h3>
              <p class="mt-3 text-slate-400 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-24 bg-slate-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col items-end justify-between gap-6 md:flex-row">
            <div>
              <h2 class="text-3xl font-bold text-slate-900">Patient Experiences</h2>
              <p class="mt-2 text-slate-600">See what our community says about our care.</p>
            </div>
            <div class="flex items-center gap-4">
              <div class="text-right">
                <p class="text-2xl font-bold text-slate-900">{{ rating }} / 5.0</p>
                <p class="text-sm text-slate-500">{{ reviewCount }} Google Reviews</p>
              </div>
              <div class="flex h-12 w-px bg-slate-200"></div>
              <UButton v-if="b.link" :to="b.link" target="_blank" color="white" class="ring-1 ring-slate-200 shadow-sm">
                View on Google
              </UButton>
            </div>
          </div>

          <div class="mt-16 grid gap-6 md:grid-cols-2 lg:grid-cols-3">
            <div v-for="rev in reviews" :key="rev.review_id" class="flex flex-col rounded-2xl bg-white p-8 shadow-sm ring-1 ring-slate-100 transition-transform hover:-translate-y-1">
              <div class="mb-6 flex items-center gap-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
                <div>
                  <p class="font-bold text-slate-900">{{ rev.Name || 'Patient' }}</p>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" :name="i <= (rev.rating_float || rev.Rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <p class="flex-grow italic text-slate-600 line-clamp-6 leading-relaxed">
                "{{ rev.text_original || rev.Description }}"
              </p>
              <p class="mt-6 text-xs font-medium text-slate-400 uppercase tracking-widest">{{ rev.When }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold text-slate-900">Visit Our Clinic</h2>
              <p class="mt-4 text-slate-600">We are conveniently located in Do Talwar, Clifton.</p>
              
              <div class="mt-10 space-y-8">
                <div class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Address</h3>
                    <p class="mt-1 text-slate-600 leading-relaxed">{{ fullAddress }}</p>
                    <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress)}`" target="_blank" variant="link" class="mt-2 p-0 text-(--brand-ink)">
                      Get Directions
                    </UButton>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div class="w-full">
                    <h3 class="font-bold text-slate-900">Opening Hours</h3>
                    <div class="mt-4 overflow-hidden rounded-xl border border-slate-100 bg-white shadow-sm">
                      <table class="w-full text-left text-sm">
                        <tbody class="divide-y divide-slate-50">
                          <tr v-for="(time, day) in hours" :key="day" 
                              :class="[mounted && today === day ? 'bg-(--brand-soft) font-semibold' : '']">
                            <td class="px-4 py-3 text-slate-900">{{ day }}</td>
                            <td class="px-4 py-3 text-right text-slate-600">
                              <span v-if="Array.isArray(time)">{{ time.join(', ') }}</span>
                              <span v-else>{{ time || 'Closed' }}</span>
                            </td>
                          </tr>
                        </tbody>
                      </table>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="h-96 w-full overflow-hidden rounded-3xl bg-slate-100 lg:h-auto">
              <iframe 
                v-if="fullAddress"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_ADDRESS&q=${encodeURIComponent(fullAddress)}`"
                class="size-full border-0 grayscale hover:grayscale-0 transition-all duration-500"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <div v-else class="flex size-full items-center justify-center text-slate-400">
                <UIcon name="i-lucide-map" class="size-12" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form -->
      <section id="contact" class="scroll-mt-24 bg-slate-50 py-24">
        <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
          <div class="rounded-3xl bg-white p-8 shadow-xl ring-1 ring-slate-100 md:p-12">
            <div class="mb-12 text-center">
              <h2 class="text-3xl font-bold text-slate-900">Send an Enquiry</h2>
              <p class="mt-2 text-slate-600">Fill out the form below and we'll open your email app with your message.</p>
            </div>

            <form @submit.prevent="submitForm" class="grid gap-6">
              <!-- Honeypot -->
              <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" aria-hidden="true" autocomplete="off" />
              
              <div class="grid gap-6 md:grid-cols-2">
                <div>
                  <label for="name" class="block text-sm font-semibold text-slate-900">Name</label>
                  <input v-model="form.name" id="name" type="text" required maxlength="100" autocomplete="name"
                         class="mt-2 block w-full rounded-xl border border-slate-200 px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-(--brand) focus:outline-hidden" />
                </div>
                <div>
                  <label for="email" class="block text-sm font-semibold text-slate-900">Email Address</label>
                  <input v-model="form.email" id="email" type="email" required maxlength="254" autocomplete="email"
                         class="mt-2 block w-full rounded-xl border border-slate-200 px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-(--brand) focus:outline-hidden" />
                </div>
              </div>

              <div>
                <label for="phone" class="block text-sm font-semibold text-slate-900">Phone (Optional)</label>
                <input v-model="form.phone" id="phone" type="tel" maxlength="30" autocomplete="tel"
                       class="mt-2 block w-full rounded-xl border border-slate-200 px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-(--brand) focus:outline-hidden" />
              </div>

              <div>
                <label for="message" class="block text-sm font-semibold text-slate-900">How can we help?</label>
                <textarea v-model="form.message" id="message" rows="4" required maxlength="2000"
                          class="mt-2 block w-full rounded-xl border border-slate-200 px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-(--brand) focus:outline-hidden"></textarea>
              </div>

              <div>
                <UButton type="submit" block size="xl" class="bg-(--brand) hover:bg-(--brand-dark) py-4 text-lg font-bold"
                         :loading="formStatus === 'sending'">
                  Send via Email
                </UButton>
                <p class="mt-3 text-center text-xs text-slate-400">
                  This form opens your email app with your message ready to send.
                </p>
              </div>

              <div v-if="formStatus === 'success'" aria-live="polite" class="rounded-xl bg-emerald-50 p-4 text-center text-emerald-800 ring-1 ring-emerald-100">
                Your email app should have opened. If it did not, contact us directly at {{ phone }}.
              </div>
            </form>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-100 py-16 text-slate-600">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 md:grid-cols-2 lg:grid-cols-4">
          <div class="lg:col-span-1">
            <div class="flex items-center gap-2">
              <div class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-5" />
              </div>
              <span class="text-xl font-bold tracking-tight text-slate-900">{{ title }}</span>
            </div>
            <p class="mt-4 text-sm leading-relaxed">
              Specialized dental healthcare clinic in Karachi, Pakistan, offering clinical precision and patient-focused results.
            </p>
          </div>
          
          <div>
            <h4 class="font-bold text-slate-900">Navigation</h4>
            <ul class="mt-4 space-y-2 text-sm">
              <li v-for="link in navLinks" :key="link.name">
                <a :href="link.href" class="hover:text-(--brand-ink)">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900">Contact</h4>
            <ul class="mt-4 space-y-2 text-sm">
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-phone" class="mt-0.5 size-4" />
                {{ phone }}
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="mt-0.5 size-4" />
                {{ city }}, PK
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900">Social</h4>
            <p class="mt-4 text-sm">Connect with us on our platforms.</p>
            <div class="mt-4 flex gap-4">
              <UButton v-if="b.link" :to="b.link" target="_blank" variant="ghost" icon="i-lucide-external-link" class="p-2" />
            </div>
          </div>
        </div>
        
        <div class="mt-16 border-t border-slate-50 pt-8 text-center text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="fixed inset-x-0 bottom-0 z-50 border-t border-slate-100 bg-white px-4 py-3 pb-[env(safe-area-inset-bottom)] md:hidden">
      <div class="flex gap-3">
        <UButton :to="`tel:${phone}`" block size="lg" class="bg-(--brand) flex-1 h-12">
          Call Now
        </UButton>
        <UButton v-if="fullAddress" :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress)}`" 
                 block size="lg" variant="ghost" class="flex-1 h-12 ring-1 ring-slate-200">
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #0284c7;
  --brand-dark: #0369a1;
  --brand-soft: #f0f9ff;
  --brand-ink: #075985;
}

/* Ensure smooth anchor jumps */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}

/* Base resets */
body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Standard Tailwind v4 Utilities like text-pretty/balance are built-in */
</style>
