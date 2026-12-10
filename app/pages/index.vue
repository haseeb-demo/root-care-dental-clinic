
<script setup lang="ts">
/**
 * Root Care Dental Clinic - Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: info } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => info.value || {})

// --- SEO & Metadata ---
const businessName = computed(() => b.value?.title || 'Root Care Dental Clinic')
const businessCategory = computed(() => b.value?.category || 'Dental Clinic')
const businessCity = computed(() => b.value?.complete_address?.city || 'Islamabad')
const businessBorough = computed(() => b.value?.complete_address?.borough || 'Rawal Town')

useSeoMeta({
  title: `${businessName.value} | Expert ${businessCategory.value} in ${businessBorough.value}, ${businessCity.value}`,
  description: `Experience professional dental care at ${businessName.value}. Specializing in painless root canals, wisdom tooth extractions, and family dentistry in ${businessBorough.value}.`,
  ogTitle: `${businessName.value} | ${businessCategory.value}`,
  ogDescription: `Top-rated dental services in ${businessCity.value}. Highly professional care, hygienic environment, and family-friendly atmosphere.`,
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessName.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longtitude || b.value?.longitude
    },
    telephone: b.value?.phone,
    url: b.value?.web_site || b.value?.link,
    image: b.value?.thumbnail,
    priceRange: '$$',
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: b.value?.review_rating || 4.9,
      reviewCount: b.value?.review_count || 223
    }
  })
])

// --- State Management ---
const isMobileMenuOpen = ref(false)
const today = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  // Use business timezone if possible, otherwise local
  const options: any = { weekday: 'long', timeZone: b.value?.timezone || 'Asia/Karachi' }
  today.value = new Intl.DateTimeFormat('en-US', options).format(new Date())
})

// --- Helpers ---
const cleanStr = (v: unknown) => typeof v === 'string' ? v.trim() : ''
const safeArr = <T>(v: unknown): T[] => Array.isArray(v) ? v as T[] : []

const closeMenu = () => { isMobileMenuOpen.value = false }

const handleEsc = (e: KeyboardEvent) => {
  if (e.key === 'Escape') closeMenu()
}

onMounted(() => {
  window.addEventListener('keydown', handleEsc)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleEsc)
})

// --- Services (Derived from Reviews & Facts) ---
const services = [
  {
    title: 'Root Canal Treatment (RCT)',
    description: 'Expert specialized care with high standards of professionalism and long-term success.',
    icon: 'i-lucide-activity'
  },
  {
    title: 'Wisdom Tooth Extraction',
    description: 'Completely painless procedures handled with surgical precision and clear aftercare guidance.',
    icon: 'i-lucide-scissors'
  },
  {
    title: 'Family Dentistry',
    description: 'Patient and respectful care for all ages, including denture work for elders and pediatric checkups.',
    icon: 'i-lucide-users'
  },
  {
    title: 'Restorative Fillings',
    description: 'Modern dental hygiene and high-quality materials for durable tooth repair and aesthetics.',
    icon: 'i-lucide-shield-check'
  }
]

// --- Review Processing ---
const processedReviews = computed(() => {
  const reviews = safeArr<any>(b.value?.user_reviews)
  return reviews
    .filter(r => cleanStr(r.Description || r.text_original))
    .slice(0, 6)
})

// --- Contact Form Logic ---
const submitContactForm = () => {
  formErrors.value = {}
  
  if (contactForm.website) {
    formStatus.value = 'success'
    return
  }

  if (!contactForm.name.trim()) formErrors.value.name = 'Name is required'
  if (!contactForm.email.trim() || !/^\S+@\S+\.\S+$/.test(contactForm.email)) {
    formErrors.value.email = 'Valid email is required'
  }
  if (!contactForm.message.trim()) formErrors.value.message = 'Message is required'

  if (Object.keys(formErrors.value).length > 0) return

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name}\n` +
    `Email: ${contactForm.email}\n` +
    `Phone: ${contactForm.phone || 'Not provided'}\n\n` +
    `Message:\n${contactForm.message}`
  )

  const recipient = b.value?.emails?.[0] || 'rootcaredentalclinicpk@gmail.com'
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// --- Navigation ---
const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Contact', href: '#contact' }
]

const primaryCTA = computed(() => {
  if (b.value?.phone) return { label: 'Call Now', href: `tel:${b.value.phone.replace(/\s+/g, '')}` }
  return { label: 'Send Enquiry', href: '#contact' }
})

const googleMapsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longtitude || b.value?.longitude
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACEME&q=${lat},${lng}`
  }
  return null
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longtitude || b.value?.longitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return b.value?.link || '#'
})
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-teal-100 selection:text-teal-900 scroll-smooth"
       style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">

    <!-- Skip Link -->
    <a href="#main-content" 
       class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-[100] focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:rounded-md focus:text-(--brand-ink) focus:font-medium">
      Skip to content
    </a>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-xl flex items-center justify-center text-white">
            <UIcon name="i-lucide-tooth" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900 hidden sm:block">
            {{ businessName }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" 
             :key="link.href" 
             :href="link.href"
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <UButton :to="primaryCTA.href"
                   size="lg"
                   color="primary"
                   class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6 shadow-sm shadow-teal-200">
            {{ primaryCTA.label }}
          </UButton>
        </div>

        <!-- Mobile Nav Toggle -->
        <button @click="isMobileMenuOpen = !isMobileMenuOpen"
                class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg transition-colors"
                aria-label="Toggle menu"
                :aria-expanded="isMobileMenuOpen"
                aria-controls="mobile-menu">
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <transition enter-active-class="transition duration-200 ease-out"
                  enter-from-class="opacity-0 -translate-y-4"
                  enter-to-class="opacity-100 translate-y-0"
                  leave-active-class="transition duration-150 ease-in"
                  leave-from-class="opacity-100 translate-y-0"
                  leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMobileMenuOpen" 
             id="mobile-menu"
             class="absolute top-20 left-0 w-full bg-white border-b border-slate-100 md:hidden overflow-hidden">
          <div class="flex flex-col p-4 gap-2">
            <a v-for="link in navLinks" 
               :key="link.href" 
               :href="link.href"
               @click="closeMenu"
               class="px-4 py-3 text-lg font-medium text-slate-900 hover:bg-slate-50 rounded-xl transition-colors">
              {{ link.label }}
            </a>
            <UButton :to="primaryCTA.href"
                     block
                     size="xl"
                     class="mt-4 bg-(--brand) hover:bg-(--brand-dark) text-white rounded-xl">
              {{ primaryCTA.label }}
            </UButton>
          </div>
        </div>
      </transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 md:pt-24 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
          <div class="max-w-2xl">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) text-(--brand-ink) rounded-full text-xs font-bold uppercase tracking-wider mb-6">
              <span class="size-1.5 bg-(--brand) rounded-full animate-pulse"></span>
              {{ businessCategory }} in {{ businessCity }}
            </div>
            <h1 class="text-5xl md:text-7xl font-extrabold text-slate-900 leading-[1.1] mb-6 text-balance">
              Expert Dental Care for a <span class="text-(--brand-ink)">Healthy Smile</span>
            </h1>
            <p class="text-lg md:text-xl text-slate-600 mb-10 leading-relaxed text-pretty">
              Comprehensive dental services at {{ businessName }}, specialized in specialized RCT and painless procedures. Dedicated to providing ethical and hygienic treatments for the whole family in {{ businessBorough }}.
            </p>
            
            <div class="flex flex-wrap gap-4">
              <UButton :to="primaryCTA.href"
                       size="xl"
                       class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-2xl px-8 py-4 shadow-xl shadow-teal-100">
                {{ primaryCTA.label }}
              </UButton>
              <UButton :to="directionsUrl"
                       variant="ghost"
                       size="xl"
                       class="text-slate-700 hover:bg-slate-50 font-bold rounded-2xl px-8">
                Get Directions
              </UButton>
            </div>

            <div v-if="b?.review_rating" class="mt-12 flex items-center gap-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <p class="text-slate-600 font-medium">
                <span class="text-slate-900 font-bold">{{ b.review_rating }}</span> / 5 rating from 
                <span class="text-slate-900 font-bold">{{ b.review_count }}</span> reviews
              </p>
            </div>
          </div>

          <div class="relative group">
            <div class="absolute -inset-4 bg-teal-50 rounded-[2.5rem] -rotate-2 group-hover:rotate-0 transition-transform duration-500"></div>
            <div class="relative aspect-4/3 overflow-hidden rounded-[2rem] shadow-2xl bg-slate-100">
              <img :src="b?.thumbnail"
                   :alt="businessName"
                   class="w-full h-full object-cover"
                   loading="eager"
                   fetchpriority="high"
                   referrerpolicy="no-referrer"
                   @error="(e: any) => e.target.style.display = 'none'" />
            </div>
            <!-- Floating Achievement -->
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-slate-50 flex items-center gap-4 max-w-xs animate-bounce-slow">
              <div class="size-12 rounded-full bg-teal-100 flex items-center justify-center text-(--brand-ink)">
                <UIcon name="i-lucide-check-circle" class="size-6" />
              </div>
              <div>
                <p class="text-xs text-slate-500 uppercase tracking-wide font-bold">Hygiene Certified</p>
                <p class="text-sm font-bold text-slate-900">Modern Clinical Care</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats Bar -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="text-center md:text-left">
            <p class="text-3xl font-black text-slate-900 mb-1">4.9+</p>
            <p class="text-sm text-slate-500 font-medium uppercase tracking-wider">Patient Rating</p>
          </div>
          <div class="text-center md:text-left border-l border-slate-200 pl-8">
            <p class="text-3xl font-black text-slate-900 mb-1">220+</p>
            <p class="text-sm text-slate-500 font-medium uppercase tracking-wider">Happy Patients</p>
          </div>
          <div class="text-center md:text-left border-l border-slate-200 pl-8">
            <p class="text-3xl font-black text-slate-900 mb-1">Expert</p>
            <p class="text-sm text-slate-500 font-medium uppercase tracking-wider">Care Standards</p>
          </div>
          <div class="text-center md:text-left border-l border-slate-200 pl-8">
            <p class="text-3xl font-black text-slate-900 mb-1">Modern</p>
            <p class="text-sm text-slate-500 font-medium uppercase tracking-wider">Equipment</p>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-20 items-center">
          <div class="order-2 md:order-1">
            <h2 class="text-4xl font-bold text-slate-900 mb-8 leading-tight">
              Compassionate Care by <span class="text-(--brand-ink)">Dr. Noman</span>
            </h2>
            <div class="space-y-6 text-slate-600 text-lg leading-relaxed">
              <p>
                At {{ businessName }}, we believe that every patient deserves a safe, peaceful, and hygienic environment for their dental treatments. Led by Dr. Noman, our team focuses on high standards of care and thorough problem resolution.
              </p>
              <p>
                Our clinic is highly praised by patients for its cleanliness and professionalism. We take the time to answer every query in detail, providing honest advice without recommending unnecessary treatments. Whether it's a routine checkup or a complex surgical procedure, you're in safe hands.
              </p>
            </div>
            
            <div class="mt-10 grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div v-for="attr in safeArr<any>(b?.about?.[0]?.options).filter(o => o.enabled)" 
                   :key="attr.name"
                   class="flex items-center gap-3 text-slate-700">
                <UIcon name="i-lucide-check" class="size-5 text-(--brand-ink)" />
                <span class="text-sm font-semibold">{{ attr.name }}</span>
              </div>
            </div>
          </div>
          <div class="order-1 md:order-2 grid grid-cols-2 gap-4">
            <div class="space-y-4 pt-12">
              <div class="bg-slate-100 aspect-square rounded-3xl overflow-hidden">
                <img src="https://images.unsplash.com/photo-1629909608135-ca29a002ce9d?q=80&w=1000&auto=format&fit=crop" 
                     alt="Modern Clinic" class="w-full h-full object-cover" />
              </div>
              <div class="bg-(--brand) aspect-video rounded-3xl p-8 flex flex-col justify-end text-white">
                <UIcon name="i-lucide-heart" class="size-10 mb-4" />
                <p class="text-xl font-bold">Hygiene First</p>
              </div>
            </div>
            <div class="space-y-4">
              <div class="bg-slate-900 aspect-video rounded-3xl p-8 flex flex-col justify-end text-white">
                <UIcon name="i-lucide-award" class="size-10 mb-4" />
                <p class="text-xl font-bold">Top Specialist</p>
              </div>
              <div class="bg-slate-100 aspect-square rounded-3xl overflow-hidden">
                 <img src="https://images.unsplash.com/photo-1576091160550-2173dba999ef?q=80&w=1000&auto=format&fit=crop" 
                      alt="Dental Equipment" class="w-full h-full object-cover" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-20">
            <h2 class="text-4xl font-bold text-slate-900 mb-6">Our Dental Specialities</h2>
            <p class="text-lg text-slate-600">
              We provide a full range of dental services with a focus on specialized treatments and patient comfort.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" 
                 :key="service.title"
                 class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm hover:shadow-xl hover:-translate-y-1 transition-all duration-300">
              <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                {{ service.description }}
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-4xl font-bold text-slate-900 mb-4">What Our Patients Say</h2>
              <p class="text-lg text-slate-600">
                Read honest feedback from individuals and families who have experienced our professional care.
              </p>
            </div>
            <div class="bg-(--brand-soft) p-6 rounded-2xl border border-(--brand)/10 flex items-center gap-6">
              <div class="text-4xl font-black text-(--brand-ink)">4.9</div>
              <div>
                <div class="flex text-amber-400 mb-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-sm font-bold text-slate-600">{{ b.review_count }} Google Reviews</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <article v-for="review in processedReviews" 
                     :key="review.review_id"
                     class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" 
                         :alt="review.Name" 
                         :text="review.Name?.charAt(0)"
                         size="md"
                         class="bg-teal-100 text-(--brand-ink)" />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-400">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <blockquote class="text-slate-600 text-sm leading-relaxed line-clamp-6 italic grow">
                "{{ review.Description || review.text_original }}"
              </blockquote>
            </article>
          </div>
        </div>
      </section>

      <!-- CTA Mid -->
      <section class="py-12">
        <div class="max-w-7xl mx-auto px-4">
          <div class="bg-slate-900 rounded-[3rem] p-8 md:p-20 text-center relative overflow-hidden">
            <div class="absolute top-0 right-0 size-64 bg-(--brand)/20 blur-[120px] rounded-full"></div>
            <div class="relative z-10 max-w-2xl mx-auto">
              <h2 class="text-3xl md:text-5xl font-bold text-white mb-8">Ready to smile again?</h2>
              <p class="text-slate-400 text-lg mb-12">
                Consult Dr. Noman for honest, professional, and painless dental treatments in Rawal Town.
              </p>
              <div class="flex flex-wrap justify-center gap-6">
                <UButton :to="primaryCTA.href"
                         size="xl"
                         class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-2xl px-12 py-4 shadow-xl">
                  {{ primaryCTA.label }}
                </UButton>
                <UButton to="#contact"
                         variant="outline"
                         size="xl"
                         class="text-white border-white/20 hover:bg-white/10 font-bold rounded-2xl px-12">
                  Contact Us
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Hours Section -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-16">
          <!-- Hours -->
          <div>
            <h2 class="text-3xl font-bold text-slate-900 mb-10">Working Hours</h2>
            <div class="space-y-1">
              <div v-for="(times, day) in b.open_hours" 
                   :key="day"
                   :class="[
                     'flex justify-between items-center px-6 py-4 rounded-2xl transition-all',
                     day === today ? 'bg-(--brand-soft) border-2 border-(--brand) scale-105 shadow-md z-10' : 'bg-slate-50'
                   ]">
                <span :class="['font-bold', day === today ? 'text-(--brand-ink)' : 'text-slate-700']">{{ day }}</span>
                <span :class="[
                        'text-sm font-semibold',
                        times?.[0] === 'Closed' ? 'text-rose-500' : 'text-slate-600'
                      ]">
                  {{ Array.isArray(times) ? times[0] : times }}
                </span>
              </div>
            </div>
            <p class="mt-6 text-sm text-slate-400 flex items-center gap-2 px-4">
              <UIcon name="i-lucide-info" class="size-4" />
              Please call ahead to confirm availability or schedule an appointment.
            </p>
          </div>

          <!-- Location -->
          <div class="flex flex-col">
            <h2 class="text-3xl font-bold text-slate-900 mb-10">Find Us</h2>
            <div class="bg-slate-100 rounded-3xl overflow-hidden grow shadow-inner relative min-h-[300px]">
              <iframe v-if="googleMapsUrl"
                      :src="googleMapsUrl"
                      width="100%"
                      height="100%"
                      style="border:0;"
                      allowfullscreen=""
                      loading="lazy"
                      referrerpolicy="no-referrer-when-downgrade"
                      class="absolute inset-0 grayscale contrast-125 opacity-90">
              </iframe>
              <div v-else class="absolute inset-0 flex items-center justify-center p-12 text-center bg-slate-200">
                <div>
                   <UIcon name="i-lucide-map-pin" class="size-12 text-slate-400 mb-4" />
                   <p class="text-slate-600 font-bold">{{ b.address }}</p>
                </div>
              </div>
            </div>
            <div class="mt-8 flex items-start gap-6">
              <div class="size-12 rounded-2xl bg-teal-50 flex items-center justify-center text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <p class="font-bold text-slate-900 mb-1">Our Address</p>
                <p class="text-slate-600 leading-relaxed">{{ b.address }}</p>
                <UButton :to="directionsUrl"
                         variant="link"
                         class="text-(--brand-ink) font-bold p-0 mt-2 h-auto">
                  Open in Google Maps
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-4xl mx-auto px-4">
          <h2 class="text-3xl font-bold text-slate-900 text-center mb-16">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-slate-100 shadow-sm overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-900">Do you offer painless procedures?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600">
                Yes, our clinic specializes in painless dentistry. Dr. Noman handles extractions and root canals with great care to ensure minimal discomfort.
              </div>
            </details>
            <details class="group bg-white rounded-2xl border border-slate-100 shadow-sm overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-900">What are your peak hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600">
                We are open Monday through Saturday from 3:00 PM to 10:00 PM. We recommend calling to book a slot to avoid waiting.
              </div>
            </details>
            <details class="group bg-white rounded-2xl border border-slate-100 shadow-sm overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-900">Is the clinic wheelchair accessible?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600">
                Yes, we have wheelchair accessible entrance, parking, and seating facilities to ensure all our patients are comfortable.
              </div>
            </details>
            <details class="group bg-white rounded-2xl border border-slate-100 shadow-sm overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-900">How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600">
                You can call us directly at {{ b.phone }} or visit our Instagram profile for online enquiries.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="bg-white rounded-[3rem] border border-slate-100 shadow-2xl overflow-hidden grid lg:grid-cols-2">
            <!-- Contact Info -->
            <div class="bg-slate-900 p-12 md:p-20 text-white relative">
              <div class="absolute bottom-0 left-0 size-48 bg-(--brand)/30 blur-[80px] rounded-full"></div>
              <h2 class="text-4xl font-bold mb-8">Get in Touch</h2>
              <p class="text-slate-400 text-lg mb-12">
                Have a dental concern? Contact us for expert advice and consultation.
              </p>
              
              <div class="space-y-10 relative z-10">
                <div v-if="b.phone" class="flex items-center gap-6">
                  <div class="size-14 rounded-2xl bg-white/10 flex items-center justify-center text-white">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-500 uppercase tracking-widest font-bold mb-1">Phone</p>
                    <a :href="`tel:${b.phone}`" class="text-xl font-bold hover:text-teal-400 transition-colors">{{ b.phone }}</a>
                  </div>
                </div>
                <div v-if="b.address" class="flex items-center gap-6">
                  <div class="size-14 rounded-2xl bg-white/10 flex items-center justify-center text-white">
                    <UIcon name="i-lucide-map" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-500 uppercase tracking-widest font-bold mb-1">Location</p>
                    <p class="text-lg font-medium">{{ b.address }}</p>
                  </div>
                </div>
                <div class="flex items-center gap-6">
                  <div class="size-14 rounded-2xl bg-white/10 flex items-center justify-center text-white">
                    <UIcon name="i-lucide-mail" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs text-slate-500 uppercase tracking-widest font-bold mb-1">Email</p>
                    <p class="text-lg font-medium">rootcaredentalclinicpk@gmail.com</p>
                  </div>
                </div>
              </div>

              <div class="mt-20 flex gap-4">
                <UButton v-for="order in safeArr<any>(b.order_online)"
                         :key="order.link"
                         :to="order.link"
                         target="_blank"
                         variant="ghost"
                         class="text-white hover:bg-white/10 rounded-xl px-4 py-2 border border-white/10">
                  <UIcon name="i-lucide-instagram" class="size-5 mr-2" />
                  Instagram
                </UButton>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="p-12 md:p-20">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
              <p class="text-slate-500 mb-10">Fill out the form and we'll get back to you shortly.</p>

              <form @submit.prevent="submitContactForm" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input v-model="contactForm.name"
                           id="name"
                           type="text"
                           required
                           maxlength="100"
                           class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                           placeholder="John Doe"
                           :aria-invalid="!!formErrors.name" />
                    <p v-if="formErrors.name" class="text-xs text-rose-500 font-medium">{{ formErrors.name }}</p>
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input v-model="contactForm.email"
                           id="email"
                           type="email"
                           required
                           maxlength="254"
                           class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                           placeholder="john@example.com"
                           :aria-invalid="!!formErrors.email" />
                    <p v-if="formErrors.email" class="text-xs text-rose-500 font-medium">{{ formErrors.email }}</p>
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input v-model="contactForm.phone"
                         id="phone"
                         type="tel"
                         maxlength="30"
                         class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                         placeholder="+92 XXX XXXXXXX" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">How can we help?</label>
                  <textarea v-model="contactForm.message"
                            id="message"
                            required
                            maxlength="2000"
                            rows="4"
                            class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"
                            placeholder="Tell us about your dental concern..."></textarea>
                  <p v-if="formErrors.message" class="text-xs text-rose-500 font-medium">{{ formErrors.message }}</p>
                </div>

                <div class="pt-4">
                  <button type="submit"
                          :disabled="formStatus === 'sending'"
                          class="w-full bg-(--brand) hover:bg-(--brand-dark) disabled:opacity-50 text-white font-bold py-4 px-8 rounded-2xl shadow-xl shadow-teal-100 transition-all flex items-center justify-center gap-3">
                    <span v-if="formStatus === 'sending'">Opening Email...</span>
                    <span v-else>Send Message</span>
                    <UIcon name="i-lucide-send" class="size-5" />
                  </button>
                  <p class="mt-4 text-center text-xs text-slate-400">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <transition enter-active-class="transition duration-300 ease-out"
                            enter-from-class="opacity-0 translate-y-2"
                            enter-to-class="opacity-100 translate-y-0">
                  <div v-if="formStatus === 'success'" class="mt-6 p-4 bg-teal-50 border border-teal-100 rounded-xl text-teal-800 text-sm font-medium flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 shrink-0" />
                    <div>
                      Your email application should have opened. If not, contact us at 
                      <span class="font-bold">rootcaredentalclinicpk@gmail.com</span>.
                    </div>
                  </div>
                </transition>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-12 overflow-hidden relative">
      <div class="max-w-7xl mx-auto px-4 relative z-10">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 pb-20 border-b border-white/5">
          <div class="lg:col-span-1">
            <div class="flex items-center gap-2 mb-8">
              <div class="size-8 bg-(--brand) rounded-lg flex items-center justify-center">
                <UIcon name="i-lucide-tooth" class="size-5" />
              </div>
              <span class="text-lg font-bold tracking-tight">{{ businessName }}</span>
            </div>
            <p class="text-slate-400 leading-relaxed text-sm">
              Professional dental services in Rawal Town. Highly hygienic environment and expert care by Dr. Noman.
            </p>
          </div>

          <div>
            <h4 class="text-white font-bold mb-8">Quick Links</h4>
            <nav class="flex flex-col gap-4">
              <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-slate-400 hover:text-white transition-colors text-sm">
                {{ link.label }}
              </a>
            </nav>
          </div>

          <div>
            <h4 class="text-white font-bold mb-8">Contact Info</h4>
            <div class="flex flex-col gap-4 text-sm text-slate-400">
              <p class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-teal-500 shrink-0" />
                {{ b.address }}
              </p>
              <p class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-teal-500 shrink-0" />
                {{ b.phone }}
              </p>
            </div>
          </div>

          <div>
            <h4 class="text-white font-bold mb-8">Newsletter</h4>
            <p class="text-slate-400 text-sm mb-6">Stay updated with our latest dental tips.</p>
            <div class="flex gap-2">
              <input type="email" placeholder="Email" class="bg-white/5 border border-white/10 rounded-lg px-4 py-2 w-full outline-hidden" />
              <UButton icon="i-lucide-arrow-right" class="bg-(--brand) hover:bg-(--brand-dark)" />
            </div>
          </div>
        </div>

        <div class="pt-12 flex flex-col md:flex-row justify-between items-center gap-8">
          <p class="text-slate-500 text-xs">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div class="flex gap-6">
            <a v-for="order in safeArr<any>(b.order_online)" 
               :key="order.link"
               :href="order.link"
               target="_blank"
               class="text-slate-500 hover:text-white transition-colors">
               <span class="sr-only">Instagram</span>
               <UIcon name="i-lucide-instagram" class="size-5" />
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-40 px-4 pb-[calc(1rem+env(safe-area-inset-bottom))] bg-linear-to-t from-white via-white/80 to-transparent pt-12">
      <div class="flex gap-3">
        <UButton v-if="b.phone"
                 :to="`tel:${b.phone.replace(/\s+/g, '')}`"
                 size="xl"
                 class="grow bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-2xl shadow-xl flex items-center justify-center gap-2">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call Now
        </UButton>
        <UButton :to="directionsUrl"
                 size="xl"
                 class="grow bg-slate-900 hover:bg-black text-white font-bold rounded-2xl shadow-xl flex items-center justify-center gap-2">
          <UIcon name="i-lucide-map-pin" class="size-5" />
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
.animate-bounce-slow {
  animation: bounce 3s infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(-5%); animation-timing-function: cubic-bezier(0.8, 0, 1, 1); }
  50% { transform: translateY(0); animation-timing-function: cubic-bezier(0, 0, 0.2, 1); }
}

.line-clamp-6 {
  display: -webkit-box;
  -webkit-line-clamp: 6;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
</style>
