<script setup lang="ts">
import { ref, computed, reactive, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded JSON data as primary source/fallback
const fallbackData = {
  "longitude": 73.11794859999999,
  "input_id": "18727e5f-a6e1-4c26-a87f-c43b0f5b8866",
  "link": "https://www.google.com/maps/place/Root+Care+Dental+Clinic/data=!4m7!3m6!1s0x38dfeb97ffc5ef51:0x97b74c606ec1f39!8m2!3d33.6848536!4d73.1179486!16s%2Fg%2F11kvp_m9d9!19sChIJUe_F_5fr3zgROR_sBsZ0ewk?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "683268162345246521",
  "title": "Root Care Dental Clinic",
  "categories": ["Dental clinic"],
  "category": "Dental clinic",
  "address": "Main Road, Main Market, near Rawal Town, Rawal Town, Islamabad, 44000, Pakistan",
  "open_hours": {
    "Friday": ["3–10 PM"],
    "Monday": ["3–10 PM"],
    "Saturday": ["3–10 PM"],
    "Sunday": ["Closed"],
    "Thursday": ["3–10 PM"],
    "Tuesday": ["3–10 PM"],
    "Wednesday": ["3–10 PM"]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 336 5403235",
  "plus_code": "M4M9+W5 Islamabad, Pakistan",
  "review_count": 223,
  "review_rating": 4.9,
  "reviews_per_rating": {
    "1": 5,
    "2": 0,
    "3": 1,
    "4": 3,
    "5": 214
  },
  "latitude": 33.6848536,
  "longtitude": 73.11794859999999,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLeaZ_FgMyK0yB1XnsZa87ckFrWI2ccgVeiMr85y6gCMvoVMI_MSowuQL2gn0dIxDpR2NzZ715g5TMEp9-4DlCzk_qSsPSUEC2uXVy1PVfMB7C1xqVcwIbe_wV_hdPHg9BdH7qMM=w408-h272-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x38dfeb97ffc5ef51:0x97b74c606ec1f39",
  "street_view_url": "",
  "place_id": "ChIJUe_F_5fr3zgROR_sBsZ0ewk",
  "images": [],
  "reservations": null,
  "order_online": [
    {
      "link": "https://www.instagram.com/rootcaredentalclinicpk/",
      "source": "instagram.com"
    }
  ],
  "menu": {
    "link": "",
    "source": ""
  },
  "complete_address": {
    "borough": "Rawal Town",
    "street": "Main Road, Main Market, near Rawal Town",
    "city": "Islamabad",
    "postal_code": "44000",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": [
    {
      "id": "accessibility",
      "name": "Accessibility",
      "options": [
        { "name": "Wheelchair accessible entrance", "enabled": true },
        { "name": "Wheelchair accessible parking lot", "enabled": true },
        { "name": "Wheelchair accessible seating", "enabled": true }
      ]
    }
  ],
  "user_reviews": [
    {
      "Name": "عثمان بن عبدالحفيظ",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjXY001JqwGh7gWaLf9HVcW34gxcX8hY8qiNAhfJMD7AW5MZlIE=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "​I got my root canal treatment done by Dr. Nauman at Root Care Dental Clinic, Rawal Town, about 1.5 years ago.\n​First of all, Dr. Nauman's expertise in his field is truly outstanding. He adheres to high standards and is exceptionally careful and professional. Throughout the root canal procedure, every step was handled with great care, and the issue was thoroughly resolved. Even after 1.5 years Alhamdulillah, I haven't experienced any problems at all.\n​The clinic is very clean, maintaining a safe and peaceful environment. Furthermore, Dr. Nauman takes the time to answer every query in detail and provides great guidance for any dental concern.\n​I highly recommend that anyone dealing with dental issues consult Dr. Nauman at least once. Thank you!",
      "Images": null,
      "When": "a month ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT21kNWVqZDJSamhXY1VGblZWSmhNRWhFVG5wVmVrRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/104209496747314946277/reviews?hl=en-US",
      "published_at": "2026-10-16T16:11:50.44961Z"
    },
    {
      "Name": "Usman Iqbal",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjWVzA8VC0iXQj8qb4yfz5fpJomQ7qsR9WUZGbOQez7r0gZ8tH9VFA=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "I’m sharing my honest review about what an exceptional service we had From Dr. Noman.\nMy wife had pain in her tooth and it was getting extreme over time. The issue has been resolved successfully. The experience was appreciated, and we are grateful for the care and treatment she received. I would like to say Thank you to Doctor Noman and the team for their time, support, and professionalism. We really appreciate your service and would recommend this dental practice to others.",
      "Images": null,
      "When": "a month ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2tSNE1ESjRTRlF6YjJGV2VtSm1jV05rUmtST05sRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/117002726854288916686/reviews?hl=en-US",
      "published_at": "2026-10-19T13:55:01.69355Z"
    },
    {
      "Name": "Zohaib Akbar (Zobee)",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjWMZD116AQ2vENlQVWOfACFevkp8BOU_qXItVSdL9AVpw1xins=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "We as a family have been visiting Dr. Noman at Root Care Dental Clinic for our dental care and we are 100% satisfied. I, my wife, my mother and our relatives all had our treatments done here and it was a wonderful experience.\n\nHe is very patient, respectful, and explains everything with great care, especially for elders. My mother had her denture work done very comfortably, and me and my wife had our checkup and fillings. All work was done with excellent hygiene and modern care.\n\nDr. Noman gives honest advice and does not recommend unnecessary treatment. Root Care Dental Clinic is very clean, with professional staff and no long waiting time. Best dentist in islamabad and rawalpindi  - highly recommended for families!",
      "Images": null,
      "When": "2 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT25GUFRHZ3pSWEJmY1hkRVRIQm9OREZLVkdoRFJXYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/108600379581238087283/reviews?hl=en-US",
      "published_at": "2026-10-02T12:07:19.15717Z"
    },
    {
      "Name": "Rija Haq",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjW1juGoldHrtwCV-jqFf1cntPfllCQILcy8TmpvCVK9GfsHo3Q=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Great experience! Best dentist I've ever been to in my life. I got both upper wisdom teeth removed and it only took like a few seconds. The procedure was completely painless and the dentist Mr. Noman explained the procedure before hand as well as explaining the aftercare. He was also pretty flexible with the timing I suggested. The atmosphere is great too. Pretty calming Overall I'm very satisfied. 👍🏼 💯",
      "Images": null,
      "When": "5 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2xvMlptd3piRzltVDNweGIza3liMDFSYm1GUFlsRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/111117412552279770580/reviews?hl=en-US",
      "published_at": "2026-06-27T16:26:44.917236Z"
    },
    {
      "Name": "Jennifer Joyel",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjX4xV4WEiMmI7gRYnhw43Ji_c1b7Ckyk2QcNEP8k84jzTkK48_1kQ=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I had a really good experience with my wisdom tooth surgery with Dr. Numan. My lower wisdom tooth extraction was quite complicated, but Dr. Numan handled the entire procedure very professionally and carefully.\nI was honestly quite worried before the surgery, but the way Dr. Numan explained everything and managed the procedure made me feel comfortable and confident. The surgery went smoothly, and I was also given proper instructions for aftercare.\n\nI had some swelling initially, which is completely normal after this type of extraction, but everything gradually improved. Today, exactly one week later, I got my stitches removed and I’m feeling completely fine.\n\nI’m really happy with the treatment and the care I received from Dr. Numan throughout the whole process. I would definitely recommend him to anyone who is nervous about wisdom tooth extraction or needs a difficult extraction done professionally.",
      "Images": null,
      "When": "3 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2kwNE9XdEpSMVYzWlhSZlJtUmlja1ZpUzA5T1FuYxAB",
      "source": "Google",
      "published_at": "2026-08-07T16:29:18.580522Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

// Runtime data fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  return live.value || fallbackData
})

// Defensive helper utilities
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// Derived business facts
const businessTitle = computed(() => cleanString(b.value?.title) || 'Root Care Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const phone = computed(() => cleanString(b.value?.phone) || '+92 336 5403235')
const formattedPhone = computed(() => phone.value.replace(/[^0-9+]/g, ''))
const phoneTelUrl = computed(() => `tel:${formattedPhone.value}`)

const rawAddress = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Rawal Town')
const street = computed(() => cleanString(b.value?.complete_address?.street) || 'Main Road, Main Market, near Rawal Town')

const fullDisplayAddress = computed(() => {
  if (rawAddress.value) return rawAddress.value
  const parts = [street.value, borough.value, city.value, 'Pakistan'].filter(Boolean)
  return parts.join(', ')
})

const rating = computed(() => safeNumber(b.value?.review_rating) || 4.9)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 223)

const instagramUrl = computed(() => {
  const onlineOrders = safeArray<{ link?: string }>(b.value?.order_online)
  const insta = onlineOrders.find(item => cleanString(item?.link).includes('instagram.com'))
  return cleanString(insta?.link) || 'https://www.instagram.com/rootcaredentalclinicpk/'
})

const mapsUrl = computed(() => {
  const link = cleanString(b.value?.link)
  if (link && (link.startsWith('http://') || link.startsWith('https://'))) {
    return link
  }
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullDisplayAddress.value)}`
})

const mapIframeUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=16&output=embed`
  }
  if (fullDisplayAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(fullDisplayAddress.value)}&z=16&output=embed`
  }
  return ''
})

// Images handling & broken state fallback
const brokenImages = ref<Record<string, boolean>>({})

function handleImgError(url: string) {
  if (url) {
    brokenImages.value[url] = true
  }
}

const thumbnailImg = computed(() => {
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && !brokenImages.value[thumb]) return thumb
  return ''
})

// Accessible Attributes
const enabledAttributes = computed(() => {
  const result: string[] = []
  const aboutGroups = safeArray<{ options?: { name?: string; enabled?: boolean }[] }>(b.value?.about)
  for (const group of aboutGroups) {
    const options = safeArray<{ name?: string; enabled?: boolean }>(group?.options)
    for (const opt of options) {
      if (opt?.enabled && opt?.name) {
        const cleaned = cleanString(opt.name)
        if (cleaned) result.push(cleaned)
      }
    }
  }
  return result
})

// Open Hours
const rawHours = computed(() => b.value?.open_hours || {})
const daysList = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const currentDay = ref<string>('')

onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const todayIndex = new Date().getDay()
    currentDay.value = days[todayIndex]
  } catch (e) {
    currentDay.value = ''
  }
})

// Selected Reviews
const reviewsList = computed(() => {
  const list = safeArray<any>(b.value?.user_reviews)
  return list.filter(r => cleanString(r?.Description) || cleanString(r?.text_original)).slice(0, 6)
})

// Review rating breakdown bar calculation
const ratingBreakdown = computed(() => {
  const dist = b.value?.reviews_per_rating || {}
  const total = reviewCount.value || 1
  return [5, 4, 3, 2, 1].map(stars => {
    const count = safeNumber(dist[String(stars)]) || 0
    const percent = Math.round((count / total) * 100)
    return { stars, count, percent }
  })
})

// Mobile Nav Menu State
const isMobileMenuOpen = ref(false)

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Contact Form State & Mailto Handler
const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

function validateForm() {
  formErrors.name = ''
  formErrors.email = ''
  formErrors.message = ''

  let isValid = true

  const trimmedName = contactForm.name.trim()
  if (!trimmedName) {
    formErrors.name = 'Please enter your full name.'
    isValid = false
  } else if (trimmedName.length > 100) {
    formErrors.name = 'Name must be 100 characters or fewer.'
    isValid = false
  }

  const trimmedEmail = contactForm.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.email = 'Please enter a valid email address.'
    isValid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.email = 'Please enter a valid email address format.'
    isValid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.email = 'Email address is too long.'
    isValid = false
  }

  const trimmedMessage = contactForm.message.trim()
  if (!trimmedMessage) {
    formErrors.message = 'Please enter your message or enquiry.'
    isValid = false
  } else if (trimmedMessage.length > 2000) {
    formErrors.message = 'Message must be 2000 characters or fewer.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  if (!validateForm()) return

  // Honeypot check
  if (contactForm.website) {
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'

  const recipient = safeArray<string>(b.value?.emails)?.[0] || ''
  const subject = encodeURIComponent(`Enquiry for ${businessTitle.value} from ${contactForm.name.trim()}`)
  const bodyText = `Name: ${contactForm.name.trim()}\nEmail: ${contactForm.email.trim()}\nPhone: ${contactForm.phone.trim() || 'Not provided'}\n\nMessage:\n${contactForm.message.trim()}`
  const body = encodeURIComponent(bodyText)

  const mailtoTarget = recipient ? recipient : 'info@example.com'
  const mailtoUrl = `mailto:${mailtoTarget}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch (e) {
    formStatus.value = 'error'
  }
}

// SEO Meta
useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${borough.value}, ${city.value}`,
  description: `Top-rated dental clinic in Rawal Town, Islamabad with 4.9★ rating. Specialist root canal treatments, wisdom tooth surgery, and family dental care by Dr. Nauman.`,
  ogTitle: `${businessTitle.value} | ${businessCategory.value} in ${city.value}`,
  ogDescription: `Trusted dental clinic in ${borough.value}, ${city.value}. High-precision root canals, painless wisdom tooth extractions, and family dental care. Call ${phone.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | ${businessCategory.value} in ${city.value}`,
  twitterDescription: `Expert dental care by Dr. Nauman at Root Care Dental Clinic in Islamabad. Gentle, painless root canals & family dentistry.`
})

// Mandatory Open Graph Declarations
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
    name: businessTitle.value
  }),
  defineWebPage({
    name: `${businessTitle.value} | ${businessCategory.value} in ${city.value}`
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    description: 'Premier dental clinic in Rawal Town, Islamabad specializing in root canals, wisdom tooth extractions, dentures, and gentle family dental care by Dr. Nauman.',
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: street.value,
      addressLocality: city.value,
      addressRegion: borough.value,
      postalCode: '44000',
      addressCountry: 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: 33.6848536,
      longitude: 73.1179486
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900"
    style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;"
  >
    <!-- Skip to main content -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-teal-700 text-white px-4 py-2 rounded-md font-medium shadow-md outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Title -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-600 rounded-lg p-1">
          <div class="size-11 rounded-xl bg-teal-600 text-white flex items-center justify-center font-bold text-xl shadow-xs group-hover:bg-teal-700 transition-colors">
            <UIcon name="i-lucide-activity" class="size-6" />
          </div>
          <div>
            <span class="block text-xl font-bold text-slate-900 tracking-tight leading-none group-hover:text-teal-700 transition-colors">
              {{ businessTitle }}
            </span>
            <span class="block text-xs font-medium text-slate-500 mt-1">
              {{ borough }}, {{ city }}
            </span>
          </div>
        </a>

        <!-- Desktop Anchor Links -->
        <nav class="hidden md:flex items-center gap-7 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-teal-700 transition-colors py-2 focus:outline-hidden focus:text-teal-700">About</a>
          <a href="#services" class="hover:text-teal-700 transition-colors py-2 focus:outline-hidden focus:text-teal-700">Services</a>
          <a href="#why-us" class="hover:text-teal-700 transition-colors py-2 focus:outline-hidden focus:text-teal-700">Why Choose Us</a>
          <a href="#reviews" class="hover:text-teal-700 transition-colors py-2 focus:outline-hidden focus:text-teal-700">Reviews</a>
          <a href="#hours" class="hover:text-teal-700 transition-colors py-2 focus:outline-hidden focus:text-teal-700">Hours</a>
          <a href="#location" class="hover:text-teal-700 transition-colors py-2 focus:outline-hidden focus:text-teal-700">Location</a>
          <a href="#faq" class="hover:text-teal-700 transition-colors py-2 focus:outline-hidden focus:text-teal-700">FAQ</a>
        </nav>

        <!-- Call CTA -->
        <div class="hidden sm:flex items-center gap-3">
          <a
            :href="phoneTelUrl"
            class="inline-flex items-center gap-2 bg-teal-600 hover:bg-teal-700 text-white px-5 py-2.5 rounded-lg font-semibold text-sm shadow-xs transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-slate-600 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div
        id="mobile-navigation"
        v-aria-expanded="isMobileMenuOpen"
        v-show="isMobileMenuOpen"
        class="md:hidden bg-white border-b border-slate-200 px-4 pt-3 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-50 px-3 rounded-md"
          @click="closeMobileMenu"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-50 px-3 rounded-md"
          @click="closeMobileMenu"
        >
          Services
        </a>
        <a
          href="#why-us"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-50 px-3 rounded-md"
          @click="closeMobileMenu"
        >
          Why Choose Us
        </a>
        <a
          href="#reviews"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-50 px-3 rounded-md"
          @click="closeMobileMenu"
        >
          Patient Reviews
        </a>
        <a
          href="#hours"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-50 px-3 rounded-md"
          @click="closeMobileMenu"
        >
          Clinic Hours
        </a>
        <a
          href="#location"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-50 px-3 rounded-md"
          @click="closeMobileMenu"
        >
          Location & Directions
        </a>
        <a
          href="#faq"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-50 px-3 rounded-md"
          @click="closeMobileMenu"
        >
          FAQ
        </a>
        <a
          href="#contact"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-slate-50 px-3 rounded-md"
          @click="closeMobileMenu"
        >
          Contact Us
        </a>
        <div class="pt-2 border-t border-slate-100 flex flex-col gap-2">
          <a
            :href="phoneTelUrl"
            class="w-full flex items-center justify-center gap-2 bg-teal-600 text-white py-3 rounded-lg font-semibold text-center"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-gradient-to-b from-teal-50/60 via-slate-50 to-slate-50 pt-12 pb-16 sm:pt-20 sm:pb-24 border-b border-slate-200/60 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Hero Left Content -->
            <div class="lg:col-span-7 space-y-6">
              
              <!-- Badge -->
              <div class="inline-flex items-center gap-2 bg-teal-100/80 text-teal-900 border border-teal-200/80 px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-semibold tracking-wide">
                <UIcon name="i-lucide-shield-check" class="size-4 text-teal-700" />
                <span>Premier Dental Clinic in {{ borough }}, {{ city }}</span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.12]">
                Painless, High-Precision Dental Care For Your Whole Family
              </h1>

              <!-- Subtitle -->
              <p class="text-lg sm:text-xl text-slate-600 text-pretty max-w-2xl leading-relaxed">
                Led by <strong class="text-slate-800 font-semibold">Dr. Nauman</strong>, Root Care Dental Clinic provides expert root canals, gentle wisdom tooth extractions, custom dentures, and preventive dentistry in a peaceful, hygienic environment.
              </p>

              <!-- Quick Highlights Badges -->
              <div class="flex flex-wrap gap-2 sm:gap-3 text-xs sm:text-sm text-slate-700 font-medium pt-1">
                <span class="inline-flex items-center gap-1.5 bg-white border border-slate-200 px-3 py-1.5 rounded-lg shadow-2xs">
                  <UIcon name="i-lucide-sparkles" class="size-4 text-teal-600" />
                  Painless Root Canals
                </span>
                <span class="inline-flex items-center gap-1.5 bg-white border border-slate-200 px-3 py-1.5 rounded-lg shadow-2xs">
                  <UIcon name="i-lucide-user-check" class="size-4 text-teal-600" />
                  Expert Wisdom Tooth Surgery
                </span>
                <span class="inline-flex items-center gap-1.5 bg-white border border-slate-200 px-3 py-1.5 rounded-lg shadow-2xs">
                  <UIcon name="i-lucide-heart-handshake" class="size-4 text-teal-600" />
                  Elderly &amp; Family Dentistry
                </span>
              </div>

              <!-- Rating summary pill -->
              <div class="flex items-center gap-3 pt-2">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                </div>
                <div class="text-sm font-semibold text-slate-800">
                  <span>{{ rating }} Rating</span>
                  <span class="text-slate-500 font-normal ml-1">({{ reviewCount }} verified reviews)</span>
                </div>
              </div>

              <!-- CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <a
                  :href="phoneTelUrl"
                  class="inline-flex items-center justify-center gap-2.5 bg-teal-600 hover:bg-teal-700 text-white px-8 py-4 rounded-xl font-bold text-base shadow-sm hover:shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                  <span>Call {{ phone }}</span>
                </a>

                <a
                  :href="instagramUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2.5 bg-white hover:bg-slate-50 text-slate-800 border border-slate-300 px-7 py-4 rounded-xl font-semibold text-base transition-colors shadow-2xs focus:outline-hidden focus:ring-2 focus:ring-slate-400"
                >
                  <UIcon name="i-lucide-instagram" class="size-5 text-pink-600" />
                  <span>Visit Instagram</span>
                </a>
              </div>

            </div>

            <!-- Hero Right Card / Image Container -->
            <div class="lg:col-span-5">
              <div class="relative bg-white rounded-3xl p-6 sm:p-8 shadow-xl border border-slate-200/80">
                
                <!-- If real thumbnail exists -->
                <div v-if="thumbnailImg" class="mb-6 overflow-hidden rounded-2xl bg-slate-100 aspect-4/3 relative">
                  <img
                    :src="thumbnailImg"
                    alt="Root Care Dental Clinic Facility"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    @error="handleImgError(thumbnailImg)"
                  />
                </div>

                <!-- Fallback Illustration / Visual Header if image missing -->
                <div v-else class="mb-6 p-6 rounded-2xl bg-teal-50 border border-teal-100 text-center">
                  <div class="size-16 mx-auto rounded-2xl bg-teal-600 text-white flex items-center justify-center mb-3 shadow-md">
                    <UIcon name="i-lucide-stethoscope" class="size-8" />
                  </div>
                  <h3 class="text-xl font-bold text-slate-900">Dr. Nauman Dental Practice</h3>
                  <p class="text-xs text-slate-600 mt-1">Specialized Care in Rawal Town, Islamabad</p>
                </div>

                <!-- Quick Appointment Info -->
                <div class="space-y-4">
                  <div class="p-4 rounded-xl bg-slate-50 border border-slate-100 flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-teal-600 shrink-0 mt-0.5" />
                    <div>
                      <span class="block text-xs font-semibold text-slate-500 uppercase tracking-wider">Clinic Timing</span>
                      <span class="text-sm font-bold text-slate-900">Monday – Saturday: 3:00 PM – 10:00 PM</span>
                      <span class="block text-xs text-slate-500 mt-0.5">Sunday: Closed</span>
                    </div>
                  </div>

                  <div class="p-4 rounded-xl bg-slate-50 border border-slate-100 flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-teal-600 shrink-0 mt-0.5" />
                    <div>
                      <span class="block text-xs font-semibold text-slate-500 uppercase tracking-wider">Location</span>
                      <span class="text-sm font-bold text-slate-900">{{ street }}</span>
                      <span class="block text-xs text-slate-500">{{ borough }}, {{ city }}</span>
                    </div>
                  </div>

                  <a
                    :href="mapsUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="w-full inline-flex items-center justify-center gap-2 bg-slate-900 hover:bg-slate-800 text-white py-3 px-4 rounded-xl text-sm font-semibold transition-colors shadow-2xs"
                  >
                    <UIcon name="i-lucide-navigation" class="size-4" />
                    <span>Get Directions on Google Maps</span>
                  </a>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / STATS BAR -->
      <section class="bg-white border-b border-slate-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-teal-700">4.9 ★</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Google Rating ({{ reviewCount }} Reviews)</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-teal-700">100%</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Patient Satisfaction Focused</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-teal-700">3–10 PM</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Mon – Sat Evening Hours</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-teal-700">Accessible</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Wheelchair Ramp &amp; Seating</div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24 border-b border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Info -->
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-teal-700 font-semibold text-sm uppercase tracking-wider">
                <UIcon name="i-lucide-info" class="size-4" />
                <span>About Root Care Dental Clinic</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
                Dedicated to Gentle, Transparent &amp; Long-Lasting Dental Health
              </h2>

              <p class="text-slate-600 leading-relaxed">
                At <strong class="text-slate-900 font-semibold">Root Care Dental Clinic</strong>, located in Main Market near Rawal Town, Islamabad, we prioritize your comfort, hygiene, and long-term oral well-being. Led by <strong class="text-slate-900 font-semibold">Dr. Nauman</strong>, our practice provides precise diagnoses and personalized dental procedures tailored to patients of all ages.
              </p>

              <p class="text-slate-600 leading-relaxed">
                Whether you require an urgent root canal treatment for severe toothache, complex wisdom tooth extraction, denture restoration for senior family members, or routine preventive checkups, we ensure every procedure is explained thoroughly beforehand with no unnecessary treatments recommended.
              </p>

              <!-- Feature bullet points -->
              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Honest &amp; Ethical Clinical Guidance</h3>
                    <p class="text-xs text-slate-600">Dr. Nauman provides clear recommendations without pushing unnecessary dental work.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Hygienic &amp; Calming Environment</h3>
                    <p class="text-xs text-slate-600">Strict sterilization standards and a comfortable setup designed to soothe nervous patients.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Full Accessibility Support</h3>
                    <p class="text-xs text-slate-600">Wheelchair-accessible entrance, seating, and dedicated parking lot for elder care convenience.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Box: Accessibility & Facility Attributes -->
            <div class="lg:col-span-6">
              <div class="bg-white rounded-3xl p-8 border border-slate-200 shadow-md space-y-6">
                <h3 class="text-xl font-bold text-slate-900 border-b border-slate-100 pb-4 flex items-center gap-2">
                  <UIcon name="i-lucide-building" class="size-5 text-teal-600" />
                  <span>Clinic Amenities &amp; Patient Features</span>
                </h3>

                <div v-if="enabledAttributes.length > 0" class="space-y-4">
                  <h4 class="text-xs font-bold text-slate-400 uppercase tracking-wider">Verified Accessibility</h4>
                  <ul class="space-y-3">
                    <li v-for="(attr, idx) in enabledAttributes" :key="idx" class="flex items-center gap-3 text-slate-700 text-sm font-medium">
                      <UIcon name="i-lucide-accessibility" class="size-5 text-teal-600 shrink-0" />
                      <span>{{ attr }}</span>
                    </li>
                  </ul>
                </div>

                <div class="pt-4 border-t border-slate-100 space-y-4">
                  <h4 class="text-xs font-bold text-slate-400 uppercase tracking-wider">Serving Areas</h4>
                  <p class="text-sm text-slate-600">
                    Conveniently accessible for families and individuals living in Rawal Town, Main Market, Islamabad, and surrounding Rawalpindi regions.
                  </p>
                </div>

                <div class="p-4 bg-teal-50 rounded-2xl border border-teal-100 text-teal-900 flex items-center justify-between">
                  <div>
                    <span class="block text-xs font-bold uppercase tracking-wider text-teal-800">Need Guidance?</span>
                    <span class="text-sm font-medium">Call us directly to speak with our staff</span>
                  </div>
                  <a
                    :href="phoneTelUrl"
                    class="bg-teal-600 text-white text-xs font-bold px-4 py-2 rounded-lg hover:bg-teal-700 transition-colors shrink-0"
                  >
                    Call Now
                  </a>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES OFFERED SECTION -->
      <section id="services" class="py-16 sm:py-24 bg-white scroll-mt-24 border-b border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 text-teal-700 font-semibold text-sm uppercase tracking-wider">
              <UIcon name="i-lucide-stethoscope" class="size-4" />
              <span>Dental Treatments</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Comprehensive Dental Treatments
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Specialized procedures delivered with utmost precision, care, and attention to patient comfort.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            
            <!-- Service 1: Root Canal Treatment -->
            <div class="bg-slate-50 rounded-2xl p-8 border border-slate-200/80 hover:border-teal-300 hover:shadow-md transition-all space-y-4">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Root Canal Treatment</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                High-precision root canal therapy designed to save infected teeth, eliminate severe toothache, and preserve your natural tooth structure for years to come.
              </p>
              <ul class="text-xs text-slate-500 space-y-2 pt-2 border-t border-slate-200/60">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-3.5 text-teal-600" />
                  <span>Painless local anesthesia procedure</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-3.5 text-teal-600" />
                  <span>Thorough infection cleanup &amp; sealing</span>
                </li>
              </ul>
            </div>

            <!-- Service 2: Wisdom Tooth Extraction -->
            <div class="bg-slate-50 rounded-2xl p-8 border border-slate-200/80 hover:border-teal-300 hover:shadow-md transition-all space-y-4">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Wisdom Tooth Surgery</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Safe, quick, and careful removal of impacted or painful upper and lower wisdom teeth, accompanied by clear pre-procedure explanations and aftercare.
              </p>
              <ul class="text-xs text-slate-500 space-y-2 pt-2 border-t border-slate-200/60">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-3.5 text-teal-600" />
                  <span>Expert handling of complex impacted teeth</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-3.5 text-teal-600" />
                  <span>Detailed aftercare &amp; stitch removal guidance</span>
                </li>
              </ul>
            </div>

            <!-- Service 3: Dentures & Prosthetics -->
            <div class="bg-slate-50 rounded-2xl p-8 border border-slate-200/80 hover:border-teal-300 hover:shadow-md transition-all space-y-4">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-heart" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Dentures &amp; Elder Care</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Custom partial and complete denture fitting tailored for senior family members, handled with exceptional patience, respect, and ergonomic comfort.
              </p>
              <ul class="text-xs text-slate-500 space-y-2 pt-2 border-t border-slate-200/60">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-3.5 text-teal-600" />
                  <span>Gentle consultations for elderly patients</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-3.5 text-teal-600" />
                  <span>Natural fit and comfortable chew restoration</span>
                </li>
              </ul>
            </div>

            <!-- Service 4: Fillings & Cavity Repair -->
            <div class="bg-slate-50 rounded-2xl p-8 border border-slate-200/80 hover:border-teal-300 hover:shadow-md transition-all space-y-4">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Dental Fillings &amp; Restorations</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Durable tooth-colored fillings to repair cavity damage, protect vulnerable enamel, and restore tooth aesthetics seamlessly.
              </p>
              <ul class="text-xs text-slate-500 space-y-2 pt-2 border-t border-slate-200/60">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-3.5 text-teal-600" />
                  <span>Composite tooth-colored material</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-3.5 text-teal-600" />
                  <span>Minimal drilling &amp; maximum tooth preservation</span>
                </li>
              </ul>
            </div>

            <!-- Service 5: General Dental Checkups -->
            <div class="bg-slate-50 rounded-2xl p-8 border border-slate-200/80 hover:border-teal-300 hover:shadow-md transition-all space-y-4">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-file-text" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Family Dental Consultations</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Routine oral checkups, scaling guidance, and early detection of dental issues for adults, children, and elderly relatives.
              </p>
              <ul class="text-xs text-slate-500 space-y-2 pt-2 border-t border-slate-200/60">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-3.5 text-teal-600" />
                  <span>Thorough visual and clinical evaluation</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-3.5 text-teal-600" />
                  <span>Honest oral hygiene advice</span>
                </li>
              </ul>
            </div>

            <!-- Service 6: Emergency Tooth Pain Care -->
            <div class="bg-slate-50 rounded-2xl p-8 border border-slate-200/80 hover:border-teal-300 hover:shadow-md transition-all space-y-4">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-phone-call" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Emergency Toothache Relief</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Immediate clinical assessment and pain management for acute dental pain, swelling, and sudden dental trauma during evening clinic hours.
              </p>
              <ul class="text-xs text-slate-500 space-y-2 pt-2 border-t border-slate-200/60">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-3.5 text-teal-600" />
                  <span>Prompt evening appointment support</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-3.5 text-teal-600" />
                  <span>Immediate pain diagnostic and mitigation</span>
                </li>
              </ul>
            </div>

          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US SECTION -->
      <section id="why-us" class="py-16 sm:py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 text-teal-400 font-semibold text-sm uppercase tracking-wider">
              <UIcon name="i-lucide-award" class="size-4" />
              <span>Why Patients Choose Us</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-white tracking-tight">
              Trusted Dental Care Supported By 200+ Verified Patient Reviews
            </h2>
            <p class="text-slate-400 text-base sm:text-lg">
              Our clinical practice is built on technical skill, ethical advice, and genuine patient empathy.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            
            <div class="bg-slate-800/80 p-6 rounded-2xl border border-slate-700/80 space-y-3">
              <div class="size-10 rounded-lg bg-teal-500/20 text-teal-400 flex items-center justify-center font-bold">
                1
              </div>
              <h3 class="text-lg font-bold text-white">Expert Clinical Skill</h3>
              <p class="text-xs text-slate-300 leading-relaxed">
                Dr. Nauman adheres to rigorous medical standards, completing complex root canals and wisdom teeth extractions smoothly and painlessly.
              </p>
            </div>

            <div class="bg-slate-800/80 p-6 rounded-2xl border border-slate-700/80 space-y-3">
              <div class="size-10 rounded-lg bg-teal-500/20 text-teal-400 flex items-center justify-center font-bold">
                2
              </div>
              <h3 class="text-lg font-bold text-white">Ethical &amp; Honest Advice</h3>
              <p class="text-xs text-slate-300 leading-relaxed">
                We believe in patient-first dentistry. We thoroughly explain your condition and never recommend unnecessary or costly procedures.
              </p>
            </div>

            <div class="bg-slate-800/80 p-6 rounded-2xl border border-slate-700/80 space-y-3">
              <div class="size-10 rounded-lg bg-teal-500/20 text-teal-400 flex items-center justify-center font-bold">
                3
              </div>
              <h3 class="text-lg font-bold text-white">Hygienic &amp; Calming</h3>
              <p class="text-xs text-slate-300 leading-relaxed">
                Our clinic maintains strict sterilization, a peaceful ambiance, and flexible appointment management with minimal wait times.
              </p>
            </div>

            <div class="bg-slate-800/80 p-6 rounded-2xl border border-slate-700/80 space-y-3">
              <div class="size-10 rounded-lg bg-teal-500/20 text-teal-400 flex items-center justify-center font-bold">
                4
              </div>
              <h3 class="text-lg font-bold text-white">Family &amp; Elder Friendly</h3>
              <p class="text-xs text-slate-300 leading-relaxed">
                Patient, respectful care designed for elders, adults, and children, complete with wheelchair access ramp and dedicated seating.
              </p>
            </div>

          </div>

        </div>
      </section>

      <!-- MID-PAGE CTA BANNER -->
      <section class="bg-teal-700 text-white py-12 sm:py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-2xl sm:text-4xl font-extrabold tracking-tight text-balance">
            Experiencing Dental Pain or Need a Professional Consultation?
          </h2>
          <p class="text-teal-100 max-w-2xl mx-auto text-sm sm:text-base">
            Visit Dr. Nauman at Root Care Dental Clinic in Main Market, Rawal Town, Islamabad during evening hours (3:00 PM – 10:00 PM).
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a
              :href="phoneTelUrl"
              class="inline-flex items-center gap-2 bg-white text-teal-900 hover:bg-teal-50 px-8 py-3.5 rounded-xl font-bold text-base shadow-sm transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ phone }}</span>
            </a>
            <a
              :href="mapsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 bg-teal-800 hover:bg-teal-900 text-white border border-teal-600 px-7 py-3.5 rounded-xl font-semibold text-base transition-colors"
            >
              <UIcon name="i-lucide-map-pin" class="size-5" />
              <span>Find Clinic on Map</span>
            </a>
          </div>
        </div>
      </section>

      <!-- CUSTOMER REVIEWS SECTION -->
      <section id="reviews" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24 border-b border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 text-teal-700 font-semibold text-sm uppercase tracking-wider">
              <UIcon name="i-lucide-star" class="size-4" />
              <span>Selected Patient Reviews</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              What Our Patients Say About Dr. Nauman
            </h2>
            <p class="text-slate-600 text-base">
              Real feedback from verified Google reviews written by patients who received treatment at Root Care Dental Clinic.
            </p>
          </div>

          <!-- Overall Rating Header & Breakdown -->
          <div class="bg-white rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-xs mb-12 max-w-4xl mx-auto">
            <div class="grid grid-cols-1 md:grid-cols-12 gap-8 items-center">
              
              <!-- Left rating score -->
              <div class="md:col-span-4 text-center md:text-left space-y-2 border-b md:border-b-0 md:border-r border-slate-100 pb-6 md:pb-0 md:pr-6">
                <div class="text-5xl font-extrabold text-slate-900">{{ rating }}</div>
                <div class="flex items-center justify-center md:justify-start gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
                </div>
                <div class="text-xs font-semibold text-slate-500">
                  Based on {{ reviewCount }} Google Reviews
                </div>
              </div>

              <!-- Right Rating Distribution Bars -->
              <div class="md:col-span-8 space-y-2">
                <div v-for="item in ratingBreakdown" :key="item.stars" class="flex items-center gap-3 text-xs">
                  <span class="font-bold text-slate-700 w-12">{{ item.stars }} stars</span>
                  <div class="grow h-2.5 bg-slate-100 rounded-full overflow-hidden">
                    <div
                      class="h-full bg-amber-400 rounded-full"
                      :style="{ width: `${item.percent}%` }"
                    ></div>
                  </div>
                  <span class="text-slate-500 w-12 text-right">{{ item.count }}</span>
                </div>
              </div>

            </div>
          </div>

          <!-- Reviews Cards Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            
            <div
              v-for="rev in reviewsList"
              :key="rev.review_id || rev.Name"
              class="bg-white p-6 rounded-2xl border border-slate-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <!-- Stars & Time -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-0.5 text-amber-400">
                    <UIcon
                      v-for="st in (rev.Rating || 5)"
                      :key="st"
                      name="i-lucide-star"
                      class="size-4 fill-amber-400"
                    />
                  </div>
                  <span class="text-xs text-slate-400">{{ rev.When || 'Verified Patient' }}</span>
                </div>

                <!-- Review Text -->
                <p class="text-xs sm:text-sm text-slate-700 leading-relaxed whitespace-pre-line">
                  "{{ cleanString(rev.text_original) || cleanString(rev.Description) }}"
                </p>
              </div>

              <!-- Author Info -->
              <div class="flex items-center gap-3 pt-4 border-t border-slate-100">
                <div class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center shrink-0 text-sm overflow-hidden">
                  <img
                    v-if="rev.ProfilePicture && !brokenImages[rev.ProfilePicture]"
                    :src="rev.ProfilePicture"
                    :alt="rev.Name || 'Patient'"
                    class="w-full h-full object-cover"
                    loading="lazy"
                    decoding="async"
                    @error="handleImgError(rev.ProfilePicture)"
                  />
                  <span v-else>{{ (rev.Name || 'P').charAt(0) }}</span>
                </div>
                <div>
                  <h3 class="text-xs font-bold text-slate-900">{{ rev.Name || 'Verified Patient' }}</h3>
                  <span class="text-[11px] text-slate-400 flex items-center gap-1">
                    <UIcon name="i-lucide-check-circle" class="size-3 text-teal-600" />
                    Google Review
                  </span>
                </div>
              </div>

            </div>

          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 sm:py-24 bg-white scroll-mt-24 border-b border-slate-200/60">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-12">
            <div class="inline-flex items-center gap-2 text-teal-700 font-semibold text-sm uppercase tracking-wider">
              <UIcon name="i-lucide-clock" class="size-4" />
              <span>Clinic Schedule</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-slate-600 text-sm sm:text-base">
              Evening consultation hours convenient for working professionals and families.
            </p>
          </div>

          <div class="bg-slate-50 rounded-3xl p-6 sm:p-8 border border-slate-200 shadow-xs space-y-3">
            <div
              v-for="day in daysList"
              :key="day"
              class="flex items-center justify-between p-3.5 rounded-xl transition-colors"
              :class="currentDay === day ? 'bg-teal-100/80 border border-teal-200 font-bold text-teal-950' : 'hover:bg-slate-100 text-slate-700'"
            >
              <div class="flex items-center gap-2 text-sm sm:text-base">
                <UIcon
                  name="i-lucide-calendar"
                  class="size-4"
                  :class="currentDay === day ? 'text-teal-700' : 'text-slate-400'"
                />
                <span>{{ day }}</span>
                <span v-if="currentDay === day" class="text-[10px] uppercase font-extrabold bg-teal-700 text-white px-2 py-0.5 rounded-full ml-2">
                  Today
                </span>
              </div>

              <div class="text-sm sm:text-base font-semibold">
                <span v-if="rawHours[day] && rawHours[day][0] !== 'Closed'" class="text-slate-900">
                  {{ rawHours[day][0] }}
                </span>
                <span v-else class="text-rose-600 font-medium">
                  Closed
                </span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24 border-b border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Info -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-teal-700 font-semibold text-sm uppercase tracking-wider">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                <span>Find Our Practice</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Clinic Location &amp; Directions
              </h2>

              <div class="space-y-4 text-slate-600 text-sm sm:text-base leading-relaxed">
                <p>
                  Root Care Dental Clinic is located at Main Road, Main Market near Rawal Town, Islamabad.
                </p>

                <div class="p-4 bg-white rounded-2xl border border-slate-200 space-y-2">
                  <span class="block text-xs font-bold text-slate-400 uppercase tracking-wider">Full Address</span>
                  <p class="text-slate-900 font-medium text-sm">
                    {{ fullDisplayAddress }}
                  </p>
                </div>

                <div class="p-4 bg-white rounded-2xl border border-slate-200 space-y-2">
                  <span class="block text-xs font-bold text-slate-400 uppercase tracking-wider">Plus Code</span>
                  <p class="text-slate-900 font-medium text-sm">
                    M4M9+W5 Islamabad, Pakistan
                  </p>
                </div>
              </div>

              <div class="pt-2">
                <a
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2.5 bg-teal-600 hover:bg-teal-700 text-white px-6 py-3.5 rounded-xl font-bold text-sm shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Right Map Embed -->
            <div class="lg:col-span-7">
              <div class="bg-white rounded-3xl p-3 border border-slate-200 shadow-md overflow-hidden aspect-16/10 sm:aspect-16/9">
                <iframe
                  v-if="mapIframeUrl"
                  :src="mapIframeUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen="false"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Root Care Dental Clinic Location Map"
                  class="rounded-2xl"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center bg-slate-100 text-slate-500 rounded-2xl text-sm">
                  Map coordinates unavailable
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS (FAQ) -->
      <section id="faq" class="py-16 sm:py-24 bg-white scroll-mt-24 border-b border-slate-200/60">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-teal-700 font-semibold text-sm uppercase tracking-wider">
              <UIcon name="i-lucide-help-circle" class="size-4" />
              <span>Patient FAQs</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-sm sm:text-base">
              Common questions about visits, procedures, and facilities at Root Care Dental Clinic.
            </p>
          </div>

          <div class="space-y-4">
            
            <details class="group bg-slate-50 rounded-2xl p-6 border border-slate-200 border-solid transition-all [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base sm:text-lg">
                <span>Who leads the dental practice at Root Care Dental Clinic?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm sm:text-base leading-relaxed">
                The clinic is headed by Dr. Nauman, an experienced dental surgeon specializing in root canal treatments, wisdom tooth surgery, dentures, and general restorative dentistry.
              </p>
            </details>

            <details class="group bg-slate-50 rounded-2xl p-6 border border-slate-200 border-solid transition-all [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base sm:text-lg">
                <span>What are the clinic's operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm sm:text-base leading-relaxed">
                Root Care Dental Clinic is open Monday through Saturday from 3:00 PM to 10:00 PM. The clinic is closed on Sundays.
              </p>
            </details>

            <details class="group bg-slate-50 rounded-2xl p-6 border border-slate-200 border-solid transition-all [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base sm:text-lg">
                <span>Where is the clinic located in Islamabad?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm sm:text-base leading-relaxed">
                The clinic is situated on Main Road, Main Market, near Rawal Town, Islamabad (Postal Code 44000).
              </p>
            </details>

            <details class="group bg-slate-50 rounded-2xl p-6 border border-slate-200 border-solid transition-all [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base sm:text-lg">
                <span>Is the clinic wheelchair accessible for elderly or disabled patients?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm sm:text-base leading-relaxed">
                Yes. Root Care Dental Clinic features a wheelchair-accessible entrance, wheelchair-accessible seating inside, and a wheelchair-accessible parking lot.
              </p>
            </details>

            <details class="group bg-slate-50 rounded-2xl p-6 border border-slate-200 border-solid transition-all [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base sm:text-lg">
                <span>How can I schedule a consultation or phone inquiry?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm sm:text-base leading-relaxed">
                You can call the clinic directly at {{ phone }} during operating hours or visit our official Instagram page for inquiries.
              </p>
            </details>

          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Left Information -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-teal-700 font-semibold text-sm uppercase tracking-wider">
                <UIcon name="i-lucide-message-square" class="size-4" />
                <span>Get In Touch</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Contact Root Care Dental Clinic
              </h2>

              <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
                Have questions about dental treatments or need to schedule an appointment with Dr. Nauman? Reach out via phone or send us a message below.
              </p>

              <!-- Direct Contact Channels -->
              <div class="space-y-4 pt-2">
                <a
                  :href="phoneTelUrl"
                  class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-slate-200 shadow-2xs hover:border-teal-300 transition-colors"
                >
                  <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-bold text-slate-400 uppercase tracking-wider">Phone Call</span>
                    <span class="text-sm font-bold text-slate-900">{{ phone }}</span>
                  </div>
                </a>

                <a
                  :href="instagramUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-slate-200 shadow-2xs hover:border-teal-300 transition-colors"
                >
                  <div class="size-10 rounded-xl bg-pink-100 text-pink-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-instagram" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-bold text-slate-400 uppercase tracking-wider">Instagram Page</span>
                    <span class="text-sm font-bold text-slate-900">@rootcaredentalclinicpk</span>
                  </div>
                </a>

                <div class="flex items-center gap-4 p-4 rounded-2xl bg-white border border-slate-200 shadow-2xs">
                  <div class="size-10 rounded-xl bg-slate-100 text-slate-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-bold text-slate-400 uppercase tracking-wider">Location</span>
                    <span class="text-sm font-bold text-slate-900">{{ street }}, {{ borough }}, {{ city }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Right Column -->
            <div class="lg:col-span-7">
              <div class="bg-white rounded-3xl p-6 sm:p-10 border border-slate-200 shadow-md">
                <h3 class="text-xl sm:text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
                <p class="text-xs sm:text-sm text-slate-500 mb-6">
                  Fill out your details below. This form prepares your enquiry message in your device's email application ready to send.
                </p>

                <form @submit.prevent="handleFormSubmit" class="space-y-5" aria-label="Contact Enquiry Form">
                  
                  <!-- Honeypot Field -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input
                      id="website-hp"
                      v-model="contactForm.website"
                      type="text"
                      tabindex="-1"
                      autocomplete="off"
                    />
                  </div>

                  <!-- Name Input -->
                  <div>
                    <label for="contact-name" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">
                      Full Name <span class="text-rose-500">*</span>
                    </label>
                    <input
                      id="contact-name"
                      v-model="contactForm.name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Your Full Name"
                      class="w-full px-4 py-3 rounded-xl bg-slate-50 border border-slate-200 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:bg-white transition-colors"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs text-rose-600 mt-1 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email Input -->
                  <div>
                    <label for="contact-email" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">
                      Email Address <span class="text-rose-500">*</span>
                    </label>
                    <input
                      id="contact-email"
                      v-model="contactForm.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="your.email@example.com"
                      class="w-full px-4 py-3 rounded-xl bg-slate-50 border border-slate-200 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:bg-white transition-colors"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-rose-600 mt-1 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <!-- Phone Input -->
                  <div>
                    <label for="contact-phone" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="contact-phone"
                      v-model="contactForm.phone"
                      type="tel"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 0000000"
                      class="w-full px-4 py-3 rounded-xl bg-slate-50 border border-slate-200 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:bg-white transition-colors"
                    />
                  </div>

                  <!-- Message Textarea -->
                  <div>
                    <label for="contact-message" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">
                      Enquiry / Message <span class="text-rose-500">*</span>
                    </label>
                    <textarea
                      id="contact-message"
                      v-model="contactForm.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="Tell us about your dental concern or appointment preference..."
                      class="w-full px-4 py-3 rounded-xl bg-slate-50 border border-slate-200 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:bg-white transition-colors"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="text-xs text-rose-600 mt-1 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Notice text -->
                  <p class="text-xs text-slate-500">
                    This form opens your default email client with your message prepared.
                  </p>

                  <!-- Submit Button -->
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full py-4 bg-teal-600 hover:bg-teal-700 disabled:bg-slate-300 text-white font-bold rounded-xl text-base shadow-xs transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-600 min-h-[44px]"
                  >
                    <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Prepare Email Message' }}</span>
                  </button>

                  <!-- Accessible Feedback Status -->
                  <div
                    v-if="formStatus === 'success'"
                    class="p-4 bg-teal-50 border border-teal-200 text-teal-900 rounded-xl text-xs sm:text-sm space-y-1"
                    aria-live="polite"
                  >
                    <p class="font-bold flex items-center gap-1.5 text-teal-800">
                      <UIcon name="i-lucide-check-circle" class="size-5" />
                      Email app opened
                    </p>
                    <p>
                      Your email application should have opened. If it did not, call us directly at <strong>{{ phone }}</strong>.
                    </p>
                  </div>

                </form>
              </div>
            </div>

          </div>

        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          
          <!-- Column 1: Brand -->
          <div class="space-y-3 md:col-span-1">
            <span class="text-lg font-bold text-white block">{{ businessTitle }}</span>
            <p class="text-xs text-slate-400 leading-relaxed">
              Gentle, high-precision root canals, wisdom tooth extractions, and family dentistry led by Dr. Nauman in Rawal Town, Islamabad.
            </p>
          </div>

          <!-- Column 2: Navigation Anchors -->
          <div class="space-y-2">
            <span class="text-xs font-bold text-slate-200 uppercase tracking-wider block">Quick Links</span>
            <ul class="space-y-1.5 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Dental Treatments</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Clinic Schedule</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Us</a></li>
            </ul>
          </div>

          <!-- Column 3: Contact Info -->
          <div class="space-y-2">
            <span class="text-xs font-bold text-slate-200 uppercase tracking-wider block">Contact &amp; Location</span>
            <p class="text-xs text-slate-300">
              Main Road, Main Market near Rawal Town, Islamabad, 44000
            </p>
            <p class="text-xs text-slate-300">
              Phone: <a :href="phoneTelUrl" class="text-teal-400 hover:underline">{{ phone }}</a>
            </p>
          </div>

          <!-- Column 4: Timings -->
          <div class="space-y-2">
            <span class="text-xs font-bold text-slate-200 uppercase tracking-wider block">Timings</span>
            <p class="text-xs text-slate-300">Mon – Sat: 3:00 PM – 10:00 PM</p>
            <p class="text-xs text-slate-400">Sunday: Closed</p>
          </div>

        </div>

        <div class="pt-8 border-t border-slate-800 text-xs text-slate-500 flex flex-col sm:flex-row items-center justify-between gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p class="text-slate-500">Rawal Town, Islamabad, Pakistan</p>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY BOTTOM ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 shadow-lg pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3">
        <a
          :href="phoneTelUrl"
          class="flex items-center justify-center gap-2 bg-teal-600 text-white py-3 rounded-xl font-bold text-sm text-center shadow-2xs"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Clinic</span>
        </a>

        <a
          :href="mapsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 bg-slate-900 text-white py-3 rounded-xl font-bold text-sm text-center shadow-2xs"
        >
          <UIcon name="i-lucide-navigation" class="size-4" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>
