<script setup lang="ts">
/**
 * Root Care Dental Clinic - Professional Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useSeoMeta, 
  useHead, 
  useSchemaOrg, 
  defineWebPage, 
  defineWebSite, 
  defineLocalBusiness,
  defineOgImage,
  definePageMeta 
} from '#imports'

// Force light mode
definePageMeta({
  colorMode: 'light'
})

/**
 * Data Fetching & Normalization
 */
const { data: info } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => info.value || {})

/**
 * SEO & Metadata
 */
const businessTitle = computed(() => b.value?.title || 'Root Care Dental Clinic')
const businessCategory = computed(() => b.value?.category || 'Dental Clinic')
const businessCity = computed(() => b.value?.complete_address?.city || 'Islamabad')
const seoTitle = computed(() => `${businessTitle.value} | Expert ${businessCategory.value} in ${businessCity.value}`)
const seoDescription = computed(() => {
  const desc = b.value?.description?.trim()
  if (desc) return desc
  return `Expert dental care by Dr. Nauman at ${businessTitle.value}. Specializing in painless root canals, wisdom tooth extractions, and family dentistry in ${businessCity.value}.`
})

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory OG Images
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

/**
 * Structured Data
 */
useSchemaOrg([
  defineWebPage(),
  defineWebSite({
    name: businessTitle.value,
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country,
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude,
    },
    telephone: b.value?.phone,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, hours]) => ({
      dayOfWeek: day,
      opens: Array.isArray(hours) ? hours[0]?.split('–')?.[0] : undefined,
      closes: Array.isArray(hours) ? hours[0]?.split('–')?.[1] : undefined,
    })),
    aggregateRating: b.value?.review_rating ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

/**
 * State Management
 */
const isMenuOpen = ref(false)
const currentDay = ref<string | null>(null)
const todayHours = computed(() => {
  if (!currentDay.value || !b.value?.open_hours) return null
  return b.value.open_hours[currentDay.value] || null
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDay.value = days[new Date().getDay()]
  
  // Close menu on Escape
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

/**
 * Contact Form Logic
 */
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleContactSubmit = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  const recipient = b.value?.emails?.[0] || 'rootcaredentalclinicpk@gmail.com'
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

/**
 * Helpers
 */
const safeFormatArray = (arr: any) => Array.isArray(arr) ? arr : []
const reviews = computed(() => {
  const all = [...safeFormatArray(b.value?.user_reviews), ...safeFormatArray(b.value?.user_reviews_extended)]
  const seen = new Set()
  return all.filter(r => {
    if (!r?.review_id || seen.has(r.review_id) || !r?.Description) return false
    seen.add(r.review_id)
    return true
  }).slice(0, 6)
})

const services = [
  { title: 'Root Canal Treatment', icon: 'i-lucide-activity', desc: 'Expert endodontic care using modern techniques for a painless experience.' },
  { title: 'Oral Surgery', icon: 'i-lucide-scissors', desc: 'Professional wisdom tooth extractions and minor oral surgeries.' },
  { title: 'Family Dentistry', icon: 'i-lucide-users', desc: 'Comprehensive dental checkups and treatments for all age groups.' },
  { title: 'Restorative Care', icon: 'i-lucide-shield-check', desc: 'High-quality dental fillings and denture work for a natural smile.' }
]

const primaryLink = computed(() => {
  if (b.value?.order_online?.[0]?.link) return b.value.order_online[0].link
  return '#contact'
})

const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_YOUR_API_KEY&q=${lat},${lng}`
  }
  return null
})

const fallbackMapLink = computed(() => {
  const address = encodeURIComponent(b.value?.address || '')
  return `https://www.google.com/maps/search/?api=1&query=${address}`
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-teal-100 selection:text-teal-900"
       style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Accessibility Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between" aria-label="Main Navigation">
        <div class="flex items-center gap-2">
          <div class="w-10 h-10 bg-(--brand) rounded-xl flex items-center justify-center text-white shrink-0">
            <UIcon name="i-lucide-stethosocpe" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900 hidden sm:block">
            {{ businessTitle }}
          </span>
        </div>

        <!-- Desktop Links -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Location</a>
          <UButton :to="primaryLink" size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-6 rounded-full shadow-md">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg transition-colors"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 px-4 py-6 space-y-4 shadow-xl">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Location', 'Contact']" 
             :key="link"
             :href="`#${link.toLowerCase()}`" 
             @click="isMenuOpen = false"
             class="block text-lg font-medium text-slate-700 px-4 py-2 hover:bg-slate-50 rounded-xl">
            {{ link }}
          </a>
          <div class="pt-4 px-4">
            <UButton block :to="primaryLink" size="xl" class="bg-(--brand) text-white rounded-xl">
              Book Now
            </UButton>
          </div>
        </div>
      </transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-24 lg:pb-32 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="text-center lg:text-left space-y-8">
              <div class="inline-flex items-center gap-2 px-3 py-1 bg-white rounded-full border border-teal-100 shadow-sm">
                <UBadge color="teal" variant="subtle" size="sm" class="rounded-full">Top Rated</UBadge>
                <span class="text-xs font-semibold text-teal-800">{{ b?.review_rating }} Rating on Google</span>
              </div>
              
              <h1 class="text-4xl md:text-5xl lg:text-6xl font-black text-slate-900 tracking-tight text-balance leading-[1.1]">
                Gentle Dental Care for <span class="text-(--brand-ink)">Healthy Smiles</span>
              </h1>
              
              <p class="text-lg text-slate-600 max-w-xl mx-auto lg:mx-0 text-pretty leading-relaxed">
                Experience pain-free dentistry at {{ businessTitle }}. Led by <strong>Dr. Nauman</strong>, we provide high-quality root canals, wisdom tooth extractions, and family care in Rawal Town, Islamabad.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <UButton :to="primaryLink" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 rounded-full h-14 text-lg font-bold shadow-lg">
                  Book Your Visit
                </UButton>
                <UButton v-if="b?.phone" :to="`tel:${b.phone.replace(/\s+/g, '')}`" size="xl" variant="ghost" class="text-(--brand-ink) hover:bg-white px-8 rounded-full h-14 text-lg font-bold border-2 border-teal-100">
                  <UIcon name="i-lucide-phone" class="mr-2" />
                  {{ b.phone }}
                </UButton>
              </div>

              <!-- Trust Signals -->
              <div class="pt-4 flex flex-wrap justify-center lg:justify-start items-center gap-6 text-slate-500">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="text-(--brand) size-5" />
                  <span class="text-sm font-medium">Painless Procedures</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="text-(--brand) size-5" />
                  <span class="text-sm font-medium">Modern Hygiene Standards</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="text-(--brand) size-5" />
                  <span class="text-sm font-medium">Emergency Care</span>
                </div>
              </div>
            </div>

            <div class="relative">
              <div class="aspect-[4/3] rounded-3xl overflow-hidden shadow-2xl bg-slate-200 border-8 border-white">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  :alt="`${businessTitle} Clinic`"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.style.display = 'none'"
                />
                <div v-else class="w-full h-full flex items-center justify-center bg-linear-to-br from-teal-500 to-teal-700 text-white p-12 text-center">
                  <div class="space-y-4">
                    <UIcon name="i-lucide-stethoscope" class="size-20 mx-auto opacity-50" />
                    <p class="text-xl font-medium tracking-tight">{{ businessTitle }} - Excellence in Endodontics</p>
                  </div>
                </div>
              </div>
              <!-- Floating Card -->
              <div class="absolute -bottom-6 -left-6 md:-left-12 bg-white p-6 rounded-2xl shadow-xl border border-slate-100 hidden sm:block">
                <div class="flex items-center gap-4">
                  <div class="bg-teal-50 p-3 rounded-xl">
                    <UIcon name="i-lucide-star" class="size-8 text-yellow-500" />
                  </div>
                  <div>
                    <p class="text-2xl font-bold text-slate-900">{{ b?.review_rating }}/5</p>
                    <p class="text-xs font-bold text-slate-500 uppercase tracking-widest">Patient Satisfaction</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-20 space-y-4">
            <h2 class="text-sm font-bold text-(--brand-ink) tracking-widest uppercase">Expertise & Care</h2>
            <p class="text-4xl font-black text-slate-900 tracking-tight">Specialized Dental Services</p>
            <p class="text-lg text-slate-600">We offer a range of treatments tailored to your comfort and dental health, using state-of-the-art equipment.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.title" class="group p-8 bg-white border border-slate-100 rounded-3xl shadow-sm hover:shadow-xl hover:-translate-y-1 transition-all duration-300">
              <div class="w-14 h-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3 tracking-tight">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed text-sm">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Dr. Nauman Highlight -->
      <section id="about" class="py-24 bg-slate-50 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <h2 class="text-3xl md:text-4xl font-black text-slate-900 mb-8 tracking-tight leading-tight">
                Honest Advice, Exceptional Expertise
              </h2>
              <div class="space-y-6 text-slate-600 text-lg leading-relaxed text-pretty">
                <p>
                  At {{ businessTitle }}, we believe dental care should be transparent and stress-free. <strong>Dr. Nauman</strong> is widely recognized in Islamabad for his patient-first approach and technical precision.
                </p>
                <p>
                  Whether it's a complicated wisdom tooth surgery or a routine filling, our clinic maintains the highest hygiene standards and utilizes modern care protocols to ensure your visit is completely comfortable.
                </p>
                <ul class="space-y-4 pt-4">
                  <li v-for="attr in safeFormatArray(b?.about?.[0]?.options).filter(o => o.enabled)" :key="attr.name" class="flex items-center gap-3">
                    <div class="bg-teal-100 p-1 rounded-full">
                      <UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" />
                    </div>
                    <span class="text-sm font-semibold text-slate-700">{{ attr.name }}</span>
                  </li>
                </ul>
              </div>
              <div class="mt-10">
                <UButton :to="primaryLink" size="lg" class="bg-(--brand) text-white font-bold rounded-full px-10">
                  Meet the Doctor
                </UButton>
              </div>
            </div>
            <div class="order-1 lg:order-2 relative">
              <div class="bg-teal-200 absolute -inset-4 rounded-3xl opacity-20 rotate-3 scale-105"></div>
              <div class="relative bg-white p-12 rounded-3xl shadow-xl border border-slate-100 text-center space-y-6">
                <div class="size-24 bg-(--brand-soft) mx-auto rounded-full flex items-center justify-center">
                  <UIcon name="i-lucide-heart-pulse" class="size-12 text-(--brand)" />
                </div>
                <blockquote class="text-2xl font-serif italic text-slate-800 leading-snug">
                  "Dr. Noman gives honest advice and does not recommend unnecessary treatment. Best dentist in Islamabad."
                </blockquote>
                <cite class="block font-bold text-slate-900 not-italic text-lg">
                  — Zohaib Akbar, Family Patient
                </cite>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="space-y-4">
              <h2 class="text-sm font-bold text-(--brand-ink) tracking-widest uppercase">Patient Stories</h2>
              <p class="text-4xl font-black text-slate-900 tracking-tight">Trust Built on 200+ Reviews</p>
            </div>
            <div class="flex items-center gap-4 bg-slate-50 p-6 rounded-2xl border border-slate-100 shrink-0">
              <div class="text-center">
                <span class="text-3xl font-black text-slate-900">{{ b?.review_rating }}</span>
                <div class="flex gap-1 justify-center mt-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= Math.floor(b?.review_rating || 0) ? 'text-yellow-400 fill-yellow-400' : 'text-slate-200'" class="size-4" />
                </div>
              </div>
              <div class="w-px h-10 bg-slate-200"></div>
              <p class="text-sm font-bold text-slate-500 uppercase tracking-tight">Google<br/>Verified</p>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="p-8 bg-white border border-slate-100 rounded-3xl shadow-xs hover:shadow-md transition-shadow flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="bg-slate-100 text-slate-400 font-bold" />
                <div>
                  <p class="font-black text-slate-900 leading-none mb-1">{{ review.Name }}</p>
                  <p class="text-xs text-slate-500 font-medium">{{ review.When || 'Recent Patient' }}</p>
                </div>
              </div>
              <div class="flex gap-1 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= (review.Rating || 5) ? 'text-yellow-400 fill-yellow-400' : 'text-slate-200'" class="size-4" />
              </div>
              <p class="text-slate-600 text-sm leading-relaxed line-clamp-6 mb-6 grow">
                "{{ review.Description }}"
              </p>
              <div v-if="review.author_url" class="pt-4 border-t border-slate-50">
                <a :href="review.author_url" target="_blank" rel="noopener noreferrer" class="text-xs font-bold text-(--brand-ink) hover:underline flex items-center">
                  Read full review on Google
                  <UIcon name="i-lucide-external-link" class="ml-1 size-3" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Hours Section -->
      <section id="contact" class="py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-20">
            <!-- Left: Info -->
            <div class="space-y-12">
              <div class="space-y-6">
                <h2 class="text-4xl font-black tracking-tight">Visit Our Clinic</h2>
                <p class="text-slate-400 text-lg leading-relaxed max-w-md">
                  Have a dental concern? Reach out to us or visit our clinic in Rawal Town. We are open late to accommodate your schedule.
                </p>
              </div>

              <div class="space-y-8">
                <div v-if="b?.address" class="flex gap-6">
                  <div class="w-12 h-12 bg-white/10 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-200 mb-1">Our Location</h3>
                    <p class="text-slate-400 text-sm leading-relaxed">{{ b.address }}</p>
                    <a :href="fallbackMapLink" target="_blank" rel="noopener noreferrer" class="inline-flex items-center mt-2 text-sm font-bold text-(--brand) hover:underline">
                      Get Directions
                    </a>
                  </div>
                </div>

                <div v-if="b?.phone" class="flex gap-6">
                  <div class="w-12 h-12 bg-white/10 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-200 mb-1">Call Us</h3>
                    <p class="text-2xl font-black text-white">{{ b.phone }}</p>
                    <p class="text-xs text-slate-500 font-medium mt-1">Available during clinic hours</p>
                  </div>
                </div>

                <div v-if="b?.open_hours" class="flex gap-6">
                  <div class="w-12 h-12 bg-white/10 rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
                  </div>
                  <div class="grow">
                    <h3 class="font-bold text-slate-200 mb-3">Clinic Hours</h3>
                    <div class="grid grid-cols-2 gap-y-2 max-w-sm">
                      <template v-for="(hours, day) in b.open_hours" :key="day">
                        <span class="text-sm" :class="day === currentDay ? 'text-teal-400 font-bold' : 'text-slate-400'">{{ day }}</span>
                        <span class="text-sm text-right" :class="day === currentDay ? 'text-teal-400 font-bold' : 'text-slate-400'">{{ Array.isArray(hours) ? hours[0] : 'Closed' }}</span>
                      </template>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right: Form -->
            <div class="bg-white rounded-3xl p-8 lg:p-12 text-slate-900 shadow-2xl">
              <h3 class="text-2xl font-black tracking-tight mb-2">Send an Enquiry</h3>
              <p class="text-slate-500 mb-8">Dr. Nauman and the team will get back to you soon.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-5">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid md:grid-cols-2 gap-5">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input 
                      v-model="form.name" 
                      id="name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                      placeholder="John Doe"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      v-model="form.email" 
                      id="email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                      placeholder="john@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input 
                    v-model="form.phone" 
                    id="phone" 
                    type="tel" 
                    maxlength="30"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                    placeholder="+92 XXX XXXXXXX"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Your Message *</label>
                  <textarea 
                    v-model="form.message" 
                    id="message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"
                    placeholder="How can we help with your smile?"
                  ></textarea>
                </div>

                <div class="pt-4">
                  <UButton 
                    type="submit" 
                    block 
                    size="xl" 
                    :loading="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-black py-4 rounded-xl shadow-lg transition-transform active:scale-95"
                  >
                    Open Email Application
                  </UButton>
                  <p class="text-[10px] text-center text-slate-400 mt-4 uppercase tracking-widest font-bold">
                    This form opens your email app to send the message
                  </p>
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 bg-teal-50 border border-teal-100 rounded-xl text-center">
                  <p class="text-teal-800 font-bold">Email app opened! Please remember to hit 'Send'.</p>
                </div>
                <div v-if="formStatus === 'error'" aria-live="polite" class="p-4 bg-red-50 border border-red-100 rounded-xl text-center">
                  <p class="text-red-800 font-bold">Please fill in all required fields.</p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- Map Fallback (Location Section) -->
      <section id="location" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <h2 class="text-sm font-bold text-(--brand-ink) tracking-widest uppercase">Visit Us</h2>
            <p class="text-4xl font-black text-slate-900 tracking-tight">Root Care Dental Clinic, Rawal Town</p>
          </div>
          
          <div class="rounded-3xl overflow-hidden shadow-2xl border-8 border-white bg-slate-100 aspect-video md:aspect-[21/9]">
            <iframe 
              v-if="mapUrl"
              :src="mapUrl"
              width="100%" 
              height="100%" 
              style="border:0;" 
              allowfullscreen 
              loading="lazy" 
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
            <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center space-y-4">
              <UIcon name="i-lucide-map" class="size-20 text-slate-300" />
              <div>
                <p class="text-lg font-bold text-slate-900">{{ b?.address || 'Islamabad, Pakistan' }}</p>
                <a :href="fallbackMapLink" target="_blank" rel="noopener noreferrer" class="inline-flex items-center mt-4 bg-(--brand) text-white px-6 py-3 rounded-full font-bold shadow-md">
                  View on Google Maps
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 border-t border-slate-200 pt-16 pb-24 md:pb-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="col-span-2 space-y-6">
            <div class="flex items-center gap-3">
              <div class="w-8 h-8 bg-(--brand) rounded-lg flex items-center justify-center text-white">
                <UIcon name="i-lucide-activity" />
              </div>
              <span class="text-xl font-black tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-slate-500 max-w-sm leading-relaxed">
              Excellence in endodontics and family dental care. Proudly serving the community of Islamabad and Rawalpindi with integrity and modern care.
            </p>
          </div>
          <div>
            <h4 class="font-black text-slate-900 mb-6 uppercase text-xs tracking-widest">Navigation</h4>
            <ul class="space-y-4">
              <li v-for="l in ['About', 'Services', 'Reviews', 'Location']" :key="l">
                <a :href="`#${l.toLowerCase()}`" class="text-slate-500 hover:text-(--brand) text-sm font-medium transition-colors">{{ l }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="font-black text-slate-900 mb-6 uppercase text-xs tracking-widest">Contact</h4>
            <ul class="space-y-4">
              <li v-if="b?.phone" class="text-slate-500 text-sm font-medium">{{ b.phone }}</li>
              <li class="text-slate-500 text-sm font-medium">Rawal Town, Islamabad</li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">
            &copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.
          </p>
          <div class="flex items-center gap-6">
            <a v-if="b?.order_online?.[0]?.link" :href="b.order_online[0].link" target="_blank" rel="noopener noreferrer" class="text-slate-400 hover:text-teal-600">
              <UIcon name="i-lucide-instagram" class="size-6" />
            </a>
            <a :href="b?.link" target="_blank" rel="noopener noreferrer" class="text-slate-400 hover:text-teal-600">
              <UIcon name="i-lucide-map" class="size-6" />
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 bg-white border-t border-slate-100 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] z-50 shadow-[0_-8px_30px_rgb(0,0,0,0.1)] flex gap-4">
      <UButton v-if="b?.phone" :to="`tel:${b.phone.replace(/\s+/g, '')}`" block size="xl" class="flex-1 bg-(--brand) text-white font-black rounded-xl">
        <UIcon name="i-lucide-phone" class="mr-2" />
        Call Now
      </UButton>
      <UButton :to="fallbackMapLink" block size="xl" variant="soft" class="flex-1 text-(--brand-ink) bg-teal-50 font-black rounded-xl">
        <UIcon name="i-lucide-map-pin" class="mr-2" />
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #0d9488;
  --brand-dark: #0f766e;
  --brand-soft: #f0fdfa;
  --brand-ink: #115e59;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  -webkit-font-smoothing: antialiased;
}

.text-balance {
  text-wrap: balance;
}

.text-pretty {
  text-wrap: pretty;
}
</style>
</template>
