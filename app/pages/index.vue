<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Types
interface CompleteAddress {
  street?: string
  city?: string
  state?: string
  postal_code?: string
  country?: string
  borough?: string
}

interface UserReview {
  review_id?: string
  Name?: string
  ProfilePicture?: string
  Rating?: number
  rating_float?: number
  Description?: string
  text_original?: string
  text_translated?: string
  Images?: string[] | null
  When?: string
  published_at?: string
  author_url?: string
}

interface OpenHours {
  Monday?: string[]
  Tuesday?: string[]
  Wednesday?: string[]
  Thursday?: string[]
  Friday?: string[]
  Saturday?: string[]
  Sunday?: string[]
}

interface BusinessData {
  title?: string
  category?: string
  categories?: string[]
  address?: string
  complete_address?: CompleteAddress
  phone?: string
  web_site?: string
  emails?: string[] | null
  open_hours?: OpenHours
  timezone?: string
  review_count?: number
  review_rating?: number
  reviews_per_rating?: Record<string, number>
  user_reviews?: UserReview[]
  user_reviews_extended?: UserReview[] | null
  thumbnail?: string
  images?: string[]
  link?: string
  latitude?: number
  longitude?: number
  longtitude?: number
}

// Default Embedded Business Data (Source of Truth Fallback)
const DEFAULT_BUSINESS_DATA: BusinessData = {
  title: "Faraz Ahmed Dental Clinic",
  category: "Dentist",
  categories: ["Dentist"],
  address: "A, Faraz Ahmed Dental Clinic, Sector 33/A Sector 41 A Korangi, Karachi, Pakistan",
  complete_address: {
    borough: "Sector 33/A Sector 41 A Korangi",
    street: "A",
    city: "Karachi",
    postal_code: "",
    state: "",
    country: "PK"
  },
  phone: "+92 321 8710432",
  web_site: "",
  emails: null,
  open_hours: {
    Monday: ["11 AM–11 PM"],
    Tuesday: ["11 AM–11 PM"],
    Wednesday: ["11 AM–11 PM"],
    Thursday: ["11 AM–11 PM"],
    Friday: ["3–11 PM"],
    Saturday: ["11 AM–11 PM"],
    Sunday: ["11 AM–11 PM"]
  },
  timezone: "Asia/Karachi",
  review_count: 3,
  review_rating: 5,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 3
  },
  latitude: 24.8234147,
  longitude: 67.1402776,
  longtitude: 67.1402776,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdSE-OeQlooD1hmptUx-qVYctvkbO1JtXoTMTL15Ghd5uwjBLbv-LYV4wa3dVSEa1qVDSgpf1G1LbtCUpeYT-BU-HKBfcADxmvTMwIUl0ZOxkkVMNrS4DQBVq9V29xcr2EwgaN6Ig=w499-h240-k-no",
  images: [],
  link: "https://www.google.com/maps/place/Faraz+Ahmed+Dental+Clinic/data=!4m7!3m6!1s0x3eb33b5b359171fd:0x8ec316be40a1f2c5!8m2!3d24.8234147!4d67.1402776!16s%2Fg%2F11p0q3bw34!19sChIJ_XGRNVs7sz4RxfKhQL4Ww44?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  user_reviews: [
    {
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2s5WWRtcG1Na3RSTUZrMk5rUnZTRU16V25OMlZuYxAB",
      Name: "Usama 111",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWArjXhHplx1Y0BJDvE6MiroiAiU5uOk9BZ5bkTQNqKrcof-7is=s120-c-rp-mo-br100",
      Rating: 5,
      rating_float: 5,
      Description: "Great experience with Dr. Faraz Ahmed. Very professional, friendly, and caring. Highly recommended! 👍",
      text_original: "Great experience with Dr. Faraz Ahmed. Very professional, friendly, and caring. Highly recommended! 👍",
      When: "2 months ago",
      published_at: "2026-09-24T02:40:13.097773Z",
      author_url: "https://www.google.com/maps/contrib/118251090583401206044/reviews?hl=en-US"
    },
    {
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUNoMC0yN3VnRRAB",
      Name: "Arsalan1245 Nadeem",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLvbIultztD9JxweGLEECwFZLKi7Axfi7GFMQ_-bKlQWuNosA=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      rating_float: 5,
      Description: "Proper guidance, well cleaned equipment and satisfying treatment",
      text_original: "Proper guidance, well cleaned equipment and satisfying treatment",
      When: "3 years ago",
      published_at: "2023-02-21T15:18:00.833154Z",
      author_url: "https://www.google.com/maps/contrib/111709986163394465873/reviews?hl=en-US"
    },
    {
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUM2dktYbHZBRRAB",
      Name: "Dr. Shumaila Naz",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUKqC16ErCHvS3dTyoOai3voJT86eAsHcKPUroiCsH38ovmQCmX=s120-c-rp-mo-br100",
      Rating: 5,
      rating_float: 5,
      Description: "Expert consultant",
      text_original: "Expert consultant",
      When: "5 years ago",
      published_at: "2021-09-01T06:19:55.554119Z",
      author_url: "https://www.google.com/maps/contrib/106079185243602688058/reviews?hl=en-US"
    }
  ]
}

// Defensive Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const str = val.trim().replace(/\s+/g, ' ')
  return str.toLowerCase() === 'n/a' ? '' : str
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Data Fetching
const { data: liveData } = await useFetch<BusinessData>('/api/info.json', {
  default: () => null
})

const b = computed<BusinessData>(() => {
  return liveData.value || DEFAULT_BUSINESS_DATA
})

// Derived Facts
const title = computed(() => cleanString(b.value?.title) || 'Faraz Ahmed Dental Clinic')
const category = computed(() => cleanString(b.value?.category) || 'Dentist')
const fullAddress = computed(() => cleanString(b.value?.address) || 'Sector 33/A Sector 41 A Korangi, Karachi, Pakistan')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Korangi')
const phone = computed(() => cleanString(b.value?.phone) || '+92 321 8710432')
const phoneTel = computed(() => phone.value.replace(/[^+\d]/g, ''))
const mapsUrl = computed(() => {
  const link = cleanString(b.value?.link)
  if (link && (link.startsWith('http://') || link.startsWith('https://'))) {
    return link
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})
const rating = computed(() => safeNumber(b.value?.review_rating) ?? 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) ?? 3)

// Latitude & Longitude validation
const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const mapIframeUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&t=&z=15&ie=UTF8&iwloc=&output=embed`
  }
  if (fullAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddress.value)}&t=&z=15&ie=UTF8&iwloc=&output=embed`
  }
  return ''
})

// Hours handling
const dayNames = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
const todayName = ref<string | null>(null)

onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const now = new Date()
    const dayStr = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz }).format(now)
    todayName.value = dayStr
  } catch {
    const fallbackDay = dayNames[new Date().getDay()]
    todayName.value = fallbackDay
  }
  
  window.addEventListener('keydown', handleGlobalKeydown)
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleGlobalKeydown)
  }
})

function handleGlobalKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    isMobileMenuOpen.value = false
  }
}

// SEO & Metadata
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const metaTitle = `${title.value} | Expert Dental Care in ${city.value}`
const metaDescription = `Faraz Ahmed Dental Clinic provides expert dental consultation, modern treatment, and sanitized procedures in ${borough.value}, ${city.value}. Top-rated 5-star dental care.`

useSeoMeta({
  title: metaTitle,
  description: metaDescription,
  ogTitle: metaTitle,
  ogDescription: metaDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle,
  twitterDescription: metaDescription
})

// Mandatory Open Graph Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Structured Data
useSchemaOrg([
  defineWebPage({
    name: title.value,
    description: metaDescription
  }),
  defineWebSite({
    name: title.value
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: title.value,
    address: {
      streetAddress: cleanString(b.value?.complete_address?.street) || 'A, Sector 33/A Sector 41 A Korangi',
      addressLocality: city.value,
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    telephone: phone.value,
    geo: (lat.value !== null && lng.value !== null) ? {
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    url: mapsUrl.value,
    image: b.value?.thumbnail || undefined,
    aggregateRating: {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])

// Mobile Menu State
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Navigation links
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Hours', href: '#hours' },
  { name: 'Location', href: '#location' },
  { name: 'FAQ', href: '#faq' },
  { name: 'Contact', href: '#contact' }
]

// Image Error Handlers
const thumbnailError = ref(false)
function onThumbnailError() {
  thumbnailError.value = true
}

// Reviews data processing
const allReviews = computed(() => {
  const primary = safeArray<UserReview>(b.value?.user_reviews)
  const extended = safeArray<UserReview>(b.value?.user_reviews_extended)
  const combined = [...primary, ...extended]
  
  const map = new Map<string, UserReview>()
  combined.forEach((rev, idx) => {
    const text = cleanString(rev?.text_original) || cleanString(rev?.text_translated) || cleanString(rev?.Description)
    if (!text) return
    const id = cleanString(rev?.review_id) || `review-${idx}`
    if (!map.has(id)) {
      map.set(id, { ...rev, Description: text })
    }
  })
  return Array.from(map.values()).slice(0, 6)
})

// Expanded reviews state
const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// FAQ Accordion Data
const faqList = computed(() => [
  {
    label: `What dental services are offered at ${title.value}?`,
    content: `We provide comprehensive dental care including expert consultation, preventive oral guidance, sanitized equipment treatments, and routine dental procedures under the supervision of Dr. Faraz Ahmed.`
  },
  {
    label: 'Where is the clinic located in Karachi?',
    content: `The clinic is located at ${fullAddress.value}. It is easily accessible within ${borough.value}, ${city.value}.`
  },
  {
    label: 'What are the operating hours of Faraz Ahmed Dental Clinic?',
    content: `We are open 7 days a week! Saturday through Thursday from 11:00 AM to 11:00 PM, and Friday from 3:00 PM to 11:00 PM.`
  },
  {
    label: 'How do I book an appointment or consult Dr. Faraz Ahmed?',
    content: `You can reach out directly by calling our phone number at ${phone.value} or sending an enquiry message via our website contact section.`
  },
  {
    label: 'What do patients say about their experience at the clinic?',
    content: `Our patients highlight Dr. Faraz Ahmed's friendly and caring approach, clear professional guidance, well-sanitized equipment, and satisfying treatment outcomes, earning a 5.0/5 rating.`
  }
])

// Contact Form State & Logic
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const submitStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const submitFeedbackMessage = ref('')

function validateForm() {
  let valid = true
  formErrors.value = { name: '', email: '', message: '' }

  const trimmedName = cleanString(formState.value.name)
  if (!trimmedName) {
    formErrors.value.name = 'Please enter your name.'
    valid = false
  } else if (trimmedName.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or fewer.'
    valid = false
  }

  const trimmedEmail = cleanString(formState.value.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.value.email = 'Please enter your email address.'
    valid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.value.email = 'Please enter a valid email address.'
    valid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.value.email = 'Email must be 254 characters or fewer.'
    valid = false
  }

  const trimmedMessage = cleanString(formState.value.message)
  if (!trimmedMessage) {
    formErrors.value.message = 'Please enter your message.'
    valid = false
  } else if (trimmedMessage.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or fewer.'
    valid = false
  }

  return valid
}

function handleContactSubmit() {
  // Check honeypot
  if (formState.value.website) {
    submitStatus.value = 'success'
    submitFeedbackMessage.value = 'Your message has been processed.'
    return
  }

  if (!validateForm()) {
    submitStatus.value = 'error'
    submitFeedbackMessage.value = 'Please correct the highlighted errors above.'
    return
  }

  submitStatus.value = 'sending'

  const senderName = cleanString(formState.value.name)
  const senderEmail = cleanString(formState.value.email)
  const senderPhone = cleanString(formState.value.phone)
  const senderMessage = formState.value.message.trim()

  const subject = `Enquiry from ${senderName} via Website`
  let body = `Name: ${senderName}\nEmail: ${senderEmail}`
  if (senderPhone) {
    body += `\nPhone: ${senderPhone}`
  }
  body += `\n\nMessage:\n${senderMessage}`

  // Recipient fallback: direct email if available, else empty string mailto trigger
  const recipientEmail = cleanString(b.value?.emails?.[0])
  const mailtoUrl = `mailto:${encodeURIComponent(recipientEmail)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    if (typeof window !== 'undefined') {
      window.location.href = mailtoUrl
    }
    submitStatus.value = 'success'
    submitFeedbackMessage.value = recipientEmail
      ? `Your email app should have opened. If it did not, send your message directly to ${recipientEmail} or call us at ${phone.value}.`
      : `Your email client has been triggered. You can also reach out directly by calling ${phone.value}.`
  } catch {
    submitStatus.value = 'error'
    submitFeedbackMessage.value = `Unable to open email client automatically. Please call us directly at ${phone.value}.`
  }
}
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900"
    style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdf4; --brand-ink: #115e59;"
  >
    <!-- Skip to Content Link for Accessibility -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-teal-700 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Brand Name -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-600 rounded-lg p-1">
          <div class="size-10 rounded-xl bg-teal-600 text-white flex items-center justify-center font-bold text-xl shadow-md shadow-teal-600/20 group-hover:bg-teal-700 transition-colors">
            <UIcon name="i-lucide-activity" class="size-6" aria-hidden="true" />
          </div>
          <div class="flex flex-col">
            <span class="font-bold text-lg leading-tight text-slate-900 group-hover:text-teal-700 transition-colors">
              {{ title }}
            </span>
            <span class="text-xs text-slate-500 font-medium tracking-wide uppercase">
              Dental Clinic • {{ city }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden md:flex items-center gap-1 lg:gap-2" aria-label="Main Navigation">
          <a
            v-for="link in navLinks"
            :key="link.href"
            :href="link.href"
            class="px-3 py-2 text-sm font-medium text-slate-600 hover:text-teal-700 hover:bg-slate-100/80 rounded-md transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          >
            {{ link.name }}
          </a>
        </nav>

        <!-- Header Call CTA -->
        <div class="hidden sm:flex items-center gap-3">
          <a
            :href="`tel:${phoneTel}`"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg text-sm font-semibold text-white bg-teal-600 hover:bg-teal-700 active:bg-teal-800 transition-colors shadow-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
          >
            <UIcon name="i-lucide-phone-call" class="size-4" aria-hidden="true" />
            <span>Call Now</span>
          </a>
        </div>

        <!-- Mobile Menu Hamburger Button -->
        <div class="flex md:hidden items-center">
          <button
            type="button"
            class="p-2.5 text-slate-700 hover:text-teal-700 hover:bg-slate-100 rounded-lg transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-600"
            :aria-expanded="isMobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle mobile menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-2 shadow-xl"
      >
        <a
          v-for="link in navLinks"
          :key="`mobile-${link.href}`"
          :href="link.href"
          class="block px-4 py-3 rounded-lg text-base font-medium text-slate-700 hover:text-teal-700 hover:bg-teal-50 transition-colors"
          @click="closeMobileMenu"
        >
          {{ link.name }}
        </a>
        <div class="pt-3 border-t border-slate-100 px-2">
          <a
            :href="`tel:${phoneTel}`"
            class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-lg text-base font-semibold text-white bg-teal-600 hover:bg-teal-700 transition-colors shadow-sm"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
            <span>Call Clinic: {{ phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-linear-to-b from-teal-50/50 via-white to-slate-50 pt-12 pb-16 lg:pt-20 lg:pb-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Left Copy Column -->
            <div class="lg:col-span-7 space-y-6 text-left">
              <!-- Category Badge -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full text-xs font-semibold uppercase tracking-wider bg-teal-100/80 text-teal-900 border border-teal-200/60">
                <UIcon name="i-lucide-shield-check" class="size-4 text-teal-700" aria-hidden="true" />
                <span>{{ category }} • {{ borough }}, {{ city }}</span>
              </div>

              <!-- Main H1 Title -->
              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.15]">
                Professional Dental Care & Patient Comfort at {{ title }}
              </h1>

              <!-- Hero Supporting Text -->
              <p class="text-base sm:text-lg text-slate-600 leading-relaxed text-pretty max-w-2xl">
                Experience expert dental consultations, gentle treatments, and high-standard sanitized care delivered by Dr. Faraz Ahmed in Korangi, Karachi. Dedicated to your healthy, confident smile.
              </p>

              <!-- Hero Ratings & Proof Badge -->
              <div class="flex flex-wrap items-center gap-4 py-2">
                <div class="flex items-center gap-1.5 bg-white px-3.5 py-2 rounded-xl shadow-xs border border-slate-200/80">
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  </div>
                  <span class="font-bold text-slate-900 text-sm ml-1">{{ rating }}.0</span>
                  <span class="text-slate-500 text-xs">({{ reviewCount }} verified reviews)</span>
                </div>
                <div class="flex items-center gap-2 text-xs font-medium text-slate-600 bg-white px-3.5 py-2 rounded-xl shadow-xs border border-slate-200/80">
                  <UIcon name="i-lucide-sparkles" class="size-4 text-teal-600" aria-hidden="true" />
                  <span>Sanitized Equipment & Expert Guidance</span>
                </div>
              </div>

              <!-- Primary & Secondary CTAs -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3 pt-2">
                <a
                  :href="`tel:${phoneTel}`"
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl text-base font-bold text-white bg-teal-600 hover:bg-teal-700 active:bg-teal-800 transition-all shadow-md shadow-teal-600/20 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
                  <span>Book Consultation: {{ phone }}</span>
                </a>
                <a
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold text-slate-700 bg-white hover:bg-slate-100 hover:text-slate-900 transition-all border border-slate-300 shadow-xs focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-teal-600" aria-hidden="true" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <!-- Right Visual Column (Thumbnail & Highlight Cards) -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 bg-linear-to-r from-teal-500 to-cyan-500 rounded-3xl blur-xl opacity-20 transform -rotate-1"></div>
                
                <div class="relative bg-white rounded-2xl shadow-xl border border-slate-200/80 overflow-hidden">
                  <!-- Thumbnail Image if available and not errored -->
                  <div v-if="b?.thumbnail && !thumbnailError" class="relative aspect-4/3 bg-slate-100">
                    <img
                      :src="b.thumbnail"
                      :alt="`${title} facility thumbnail`"
                      class="w-full h-full object-cover"
                      loading="eager"
                      fetchpriority="high"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      @error="onThumbnailError"
                    />
                    <div class="absolute inset-0 bg-linear-to-t from-slate-900/60 via-transparent to-transparent"></div>
                    <div class="absolute bottom-4 left-4 right-4 text-white">
                      <p class="text-xs font-semibold uppercase tracking-wider text-teal-300">Karachi Clinic</p>
                      <p class="text-base font-bold drop-shadow-xs">{{ title }}</p>
                    </div>
                  </div>

                  <!-- Fallback Graphic Illustration if no photo -->
                  <div v-else class="aspect-4/3 bg-linear-to-br from-teal-700 to-slate-900 p-8 flex flex-col justify-between text-white relative">
                    <div class="flex justify-between items-start">
                      <div class="size-12 rounded-2xl bg-white/10 backdrop-blur-md flex items-center justify-center border border-white/20">
                        <UIcon name="i-lucide-heart-pulse" class="size-7 text-teal-300" aria-hidden="true" />
                      </div>
                      <UBadge color="teal" variant="soft" class="font-semibold">Top Rated 5.0</UBadge>
                    </div>
                    <div>
                      <h2 class="text-2xl font-bold text-white mb-1">Dr. Faraz Ahmed</h2>
                      <p class="text-sm text-teal-100">Consultant Dental Surgeon</p>
                      <p class="text-xs text-slate-300 mt-2 flex items-center gap-1">
                        <UIcon name="i-lucide-map-pin" class="size-3.5" aria-hidden="true" />
                        {{ borough }}, {{ city }}
                      </p>
                    </div>
                  </div>

                  <!-- Quick Stats Bar Below Visual -->
                  <div class="p-5 bg-slate-50 grid grid-cols-2 gap-4 border-t border-slate-100 text-left">
                    <div class="space-y-0.5">
                      <div class="text-xs text-slate-500 font-medium">Rating Score</div>
                      <div class="text-lg font-bold text-slate-900 flex items-center gap-1">
                        <span>5.0 / 5.0</span>
                        <UIcon name="i-lucide-star" class="size-4 text-amber-400 fill-amber-400" aria-hidden="true" />
                      </div>
                    </div>
                    <div class="space-y-0.5">
                      <div class="text-xs text-slate-500 font-medium">Weekly Availability</div>
                      <div class="text-lg font-bold text-teal-700">7 Days Open</div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights & Key Metrics Bar -->
      <section id="highlights" class="scroll-mt-24 py-8 bg-white border-y border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-teal-700 flex items-center justify-center gap-1">
                <span>5.0</span>
                <UIcon name="i-lucide-star" class="size-5 text-amber-400 fill-amber-400" aria-hidden="true" />
              </div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">100% 5-Star Patient Reviews</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-slate-900">7 Days</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Open Monday – Sunday</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-slate-900">Sanitized</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Clean & Sterilized Equipment</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50/80 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-slate-900">{{ borough }}</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Convenient {{ city }} Location</div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Info Cards -->
            <div class="lg:col-span-5 space-y-4">
              <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 space-y-4">
                <div class="size-10 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-user-check" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Patient-Centric Dental Practice</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  At {{ title }}, patient care is built on clear communication, thorough guidance, and attentive treatment. Patients consistently highlight the friendly, caring approach of Dr. Faraz Ahmed.
                </p>
              </div>

              <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 space-y-4">
                <div class="size-10 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-shield-clean" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Hygiene & Sterilization Standards</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Every procedure utilizes well-cleaned and sterilized dental equipment, providing a safe, hygienic environment for oral health consultations and routine dental procedures.
                </p>
              </div>
            </div>

            <!-- Right Descriptive Content -->
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-teal-700">
                <span class="w-8 h-0.5 bg-teal-600"></span>
                <span>About Our Clinic</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
                Comprehensive Dental Care You Can Trust in Korangi
              </h2>

              <p class="text-slate-600 leading-relaxed">
                {{ title }} serves the local community of {{ borough }} and greater {{ city }} with personalized dental consultations. Whether you require general dental check-ups, specialized advice, or ongoing treatment, Dr. Faraz Ahmed ensures proper guidance throughout your visit.
              </p>

              <div class="border-t border-slate-200 pt-6 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h4 class="font-semibold text-slate-900 text-sm">Proper Professional Guidance</h4>
                    <p class="text-xs text-slate-500">Clear explanation of dental conditions & treatment options.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h4 class="font-semibold text-slate-900 text-sm">Clean & Sanitized Environment</h4>
                    <p class="text-xs text-slate-500">Strict hygiene protocols for patient peace of mind.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h4 class="font-semibold text-slate-900 text-sm">Daily Evening Hours</h4>
                    <p class="text-xs text-slate-500">Convenient timing up to 11:00 PM every day.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h4 class="font-semibold text-slate-900 text-sm">Expert Consultation</h4>
                    <p class="text-xs text-slate-500">Dedicated care by experienced dental practitioner.</p>
                  </div>
                </div>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- Services & Care Categories Section -->
      <section id="services" class="scroll-mt-24 py-16 lg:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-full border border-teal-200/60">
              Dental Services & Consultation
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Our Dental Care Offerings
            </h2>
            <p class="text-slate-600 text-base">
              Providing patient-oriented oral healthcare, routine checkups, and consultations tailored to your individual dental needs.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200/80 hover:shadow-md transition-all space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-600 text-white flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-stethoscope" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Dental Consultations</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Thorough oral examinations and expert diagnosis by Dr. Faraz Ahmed. Receive personalized advice and treatment planning for optimal dental health.
                </p>
              </div>
              <ul class="text-xs text-slate-500 space-y-2 pt-2 border-t border-slate-200/60">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-teal-600" aria-hidden="true" />
                  <span>Comprehensive oral check-ups</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-teal-600" aria-hidden="true" />
                  <span>Clear treatment guidance</span>
                </li>
              </ul>
            </div>

            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200/80 hover:shadow-md transition-all space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-600 text-white flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-sparkle" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Preventive & Routine Care</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Maintain your oral hygiene with regular dental cleaning, preventive procedures, and guidance on maintaining healthy teeth and gums.
                </p>
              </div>
              <ul class="text-xs text-slate-500 space-y-2 pt-2 border-t border-slate-200/60">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-teal-600" aria-hidden="true" />
                  <span>Sanitized dental instruments</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-teal-600" aria-hidden="true" />
                  <span>Gentle patient management</span>
                </li>
              </ul>
            </div>

            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200/80 hover:shadow-md transition-all space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-teal-600 text-white flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-shield-alert" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Emergency & Evening Appointments</h3>
                <p class="text-sm text-slate-600 leading-relaxed">
                  Operating until 11:00 PM daily to accommodate urgent dental concerns, evening consultations, and convenient after-work clinic visits.
                </p>
              </div>
              <ul class="text-xs text-slate-500 space-y-2 pt-2 border-t border-slate-200/60">
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-teal-600" aria-hidden="true" />
                  <span>Open 7 days a week</span>
                </li>
                <li class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-teal-600" aria-hidden="true" />
                  <span>Late evening hours to 11 PM</span>
                </li>
              </ul>
            </div>

          </div>

          <!-- Mid Section CTA Banner -->
          <div class="mt-16 bg-linear-to-r from-teal-900 via-slate-900 to-teal-950 rounded-3xl p-8 sm:p-12 text-white shadow-xl flex flex-col md:flex-row items-center justify-between gap-8">
            <div class="space-y-2 text-center md:text-left max-w-xl">
              <h3 class="text-2xl sm:text-3xl font-bold text-white">Need a Dental Consultation?</h3>
              <p class="text-teal-100 text-sm sm:text-base">
                Get in touch directly with {{ title }} in Korangi to schedule your visit or ask a question.
              </p>
            </div>
            <div class="flex flex-col sm:flex-row gap-4 w-full md:w-auto shrink-0">
              <a
                :href="`tel:${phoneTel}`"
                class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl font-bold text-slate-900 bg-teal-300 hover:bg-teal-200 transition-colors shadow-md text-sm"
              >
                <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                <span>Call {{ phone }}</span>
              </a>
            </div>
          </div>

        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
            <div class="space-y-3">
              <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-100/60 px-3 py-1 rounded-full border border-teal-200">
                Patient Feedback
              </span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Selected Patient Reviews
              </h2>
              <p class="text-slate-600 text-sm sm:text-base max-w-2xl">
                Real feedback shared by patients who received treatment and consultations at {{ title }}.
              </p>
            </div>

            <!-- Aggregate Rating Badge -->
            <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-xs flex items-center gap-4 shrink-0">
              <div class="text-3xl font-black text-slate-900">5.0</div>
              <div>
                <div class="flex items-center text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                </div>
                <div class="text-xs text-slate-500 font-medium mt-0.5">Based on {{ reviewCount }} Google Reviews</div>
              </div>
            </div>
          </div>

          <!-- Reviews Cards Grid -->
          <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div
              v-for="(rev, idx) in allReviews"
              :key="rev.review_id || idx"
              class="bg-white p-6 rounded-2xl border border-slate-200 shadow-xs flex flex-col justify-between space-y-4 hover:shadow-md transition-shadow"
            >
              <div class="space-y-3">
                <!-- Stars & Date -->
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="s in (rev.Rating || 5)" :key="s" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  </div>
                  <span class="text-xs text-slate-400 font-medium">{{ rev.When || 'Verified Review' }}</span>
                </div>

                <!-- Review Text -->
                <p class="text-sm text-slate-700 leading-relaxed italic">
                  "{{ rev.Description }}"
                </p>
              </div>

              <!-- Author Info -->
              <div class="pt-4 border-t border-slate-100 flex items-center gap-3">
                <div v-if="rev.ProfilePicture" class="size-10 rounded-full overflow-hidden bg-slate-100 shrink-0">
                  <img
                    :src="rev.ProfilePicture"
                    :alt="`${rev.Name || 'Patient'} profile picture`"
                    class="w-full h-full object-cover"
                    loading="lazy"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                </div>
                <div v-else class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center shrink-0 text-sm">
                  {{ (rev.Name || 'P')[0] }}
                </div>
                <div class="overflow-hidden">
                  <h3 class="text-sm font-bold text-slate-900 truncate">{{ rev.Name || 'Patient' }}</h3>
                  <a
                    v-if="rev.author_url"
                    :href="rev.author_url"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="text-xs text-teal-600 hover:underline flex items-center gap-1"
                  >
                    <span>Verified Google Patient</span>
                    <UIcon name="i-lucide-external-link" class="size-3" aria-hidden="true" />
                  </a>
                  <span v-else class="text-xs text-slate-400">Verified Patient</span>
                </div>
              </div>

            </div>
          </div>

        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 py-16 lg:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-12">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-full border border-teal-200">
              Schedule & Availability
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Clinic Opening Hours
            </h2>
            <p class="text-slate-600 text-sm sm:text-base">
              Convenient daily evening hours in {{ borough }}, {{ city }}.
            </p>
          </div>

          <!-- Hours Table Card -->
          <div class="max-w-2xl mx-auto bg-slate-50 rounded-2xl border border-slate-200 overflow-hidden shadow-sm">
            <div class="p-4 bg-teal-700 text-white flex items-center justify-between px-6">
              <div class="flex items-center gap-2 font-bold text-base">
                <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
                <span>Weekly Schedule</span>
              </div>
              <span class="text-xs bg-teal-800 px-3 py-1 rounded-full font-medium text-teal-100">
                Timezone: {{ b?.timezone || 'Asia/Karachi' }}
              </span>
            </div>

            <div class="divide-y divide-slate-200/80">
              <div
                v-for="day in ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']"
                :key="day"
                class="px-6 py-4 flex items-center justify-between transition-colors"
                :class="todayName === day ? 'bg-teal-50/90 font-semibold' : 'hover:bg-slate-100/50'"
              >
                <div class="flex items-center gap-3">
                  <span class="text-sm text-slate-900">{{ day }}</span>
                  <span v-if="todayName === day" class="text-xs bg-teal-600 text-white px-2 py-0.5 rounded-full font-bold">
                    Today
                  </span>
                </div>
                <div class="text-sm text-slate-700 font-medium">
                  <template v-if="b?.open_hours?.[day as keyof OpenHours]?.length">
                    {{ b.open_hours[day as keyof OpenHours]!.join(', ') }}
                  </template>
                  <template v-else>
                    Closed
                  </template>
                </div>
              </div>
            </div>

            <div class="p-4 bg-slate-100/70 border-t border-slate-200 text-center text-xs text-slate-500">
              Appointments or walk-in consultations available during open hours. Call ahead at <a :href="`tel:${phoneTel}`" class="text-teal-700 underline font-semibold">{{ phone }}</a>.
            </div>
          </div>

        </div>
      </section>

      <!-- Location & Map Section -->
      <section id="location" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Address details -->
            <div class="lg:col-span-5 space-y-6 text-left">
              <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-100/60 px-3 py-1 rounded-full border border-teal-200">
                Find Our Clinic
              </span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Location & Directions
              </h2>
              <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
                Faraz Ahmed Dental Clinic is situated in Korangi, Karachi, accessible to local residents across Sector 33/A and Sector 41 A.
              </p>

              <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-xs space-y-4">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Full Address</h3>
                    <p class="text-sm text-slate-600 mt-0.5 leading-relaxed">
                      {{ fullAddress }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-4 pt-3 border-t border-slate-100">
                  <div class="size-10 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Phone Contact</h3>
                    <p class="text-sm text-slate-600 mt-0.5">
                      <a :href="`tel:${phoneTel}`" class="text-teal-700 hover:underline font-semibold">
                        {{ phone }}
                      </a>
                    </p>
                  </div>
                </div>
              </div>

              <div>
                <a
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl font-bold text-white bg-teal-600 hover:bg-teal-700 transition-colors shadow-sm text-sm"
                >
                  <UIcon name="i-lucide-navigation" class="size-5" aria-hidden="true" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7">
              <div class="bg-white p-2 rounded-2xl border border-slate-200 shadow-md overflow-hidden aspect-4/3 sm:aspect-16/9 w-full">
                <iframe
                  v-if="mapIframeUrl"
                  :src="mapIframeUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Faraz Ahmed Dental Clinic Location Map"
                  class="rounded-xl w-full h-full"
                ></iframe>
                <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center text-slate-500 text-sm">
                  Map coordinates unavailable
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- Frequently Asked Questions (FAQ) Section -->
      <section id="faq" class="scroll-mt-24 py-16 lg:py-24 bg-white border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-12">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-full border border-teal-200">
              Helpful Answers
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-sm sm:text-base">
              Find quick answers regarding our services, operating hours, and dental clinic location.
            </p>
          </div>

          <!-- FAQ Accordion -->
          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqList"
              :key="idx"
              class="group bg-slate-50 rounded-2xl border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden cursor-pointer"
            >
              <summary class="flex items-center justify-between font-bold text-slate-900 text-base sm:text-lg focus:outline-hidden">
                <span>{{ item.label }}</span>
                <span class="ml-4 shrink-0 transition-transform duration-200 group-open:rotate-180 text-teal-700">
                  <UIcon name="i-lucide-chevron-down" class="size-5" aria-hidden="true" />
                </span>
              </summary>
              <div class="mt-4 text-sm text-slate-600 leading-relaxed border-t border-slate-200/60 pt-4">
                {{ item.content }}
              </div>
            </details>
          </div>

        </div>
      </section>

      <!-- Contact Section & Direct Form -->
      <section id="contact" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-6 text-left">
              <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-100/60 px-3 py-1 rounded-full border border-teal-200">
                Get In Touch
              </span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Contact Faraz Ahmed Dental Clinic
              </h2>
              <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
                Have a question about dental treatments or want to schedule a visit? Reach out by phone or send your enquiry message below.
              </p>

              <div class="space-y-4">
                <div class="flex items-start gap-4 p-4 bg-white rounded-xl border border-slate-200">
                  <UIcon name="i-lucide-phone-call" class="size-6 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Direct Phone</h3>
                    <p class="text-sm text-slate-600 mt-1">
                      <a :href="`tel:${phoneTel}`" class="text-teal-700 font-bold hover:underline">
                        {{ phone }}
                      </a>
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 bg-white rounded-xl border border-slate-200">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Clinic Location</h3>
                    <p class="text-sm text-slate-600 mt-1">
                      {{ fullAddress }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 bg-white rounded-xl border border-slate-200">
                  <UIcon name="i-lucide-clock" class="size-6 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Working Hours</h3>
                    <p class="text-xs text-slate-600 mt-1">
                      Mon–Thu, Sat–Sun: 11:00 AM – 11:00 PM<br />
                      Friday: 3:00 PM – 11:00 PM
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Native HTML Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-sm">
                <h3 class="text-xl font-bold text-slate-900 mb-2">Send an Enquiry Message</h3>
                <p class="text-xs text-slate-500 mb-6">
                  Fill in your details below. Submitting this form prepares your message in your default email application.
                </p>

                <!-- Feedback Message Banner -->
                <div
                  v-if="submitFeedbackMessage"
                  aria-live="polite"
                  class="mb-6 p-4 rounded-xl text-sm font-medium"
                  :class="submitStatus === 'success' ? 'bg-teal-50 text-teal-800 border border-teal-200' : 'bg-rose-50 text-rose-800 border border-rose-200'"
                >
                  {{ submitFeedbackMessage }}
                </div>

                <form @submit.prevent="handleContactSubmit" class="space-y-4" novalidate>
                  <!-- Honeypot Input for Spam Protection -->
                  <input
                    type="text"
                    name="website"
                    v-model="formState.website"
                    tabindex="-1"
                    autocomplete="off"
                    aria-hidden="true"
                    class="sr-only"
                  />

                  <!-- Name Field -->
                  <div>
                    <label for="contact-name" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                      Your Full Name <span class="text-rose-500">*</span>
                    </label>
                    <input
                      id="contact-name"
                      type="text"
                      v-model="formState.name"
                      maxlength="100"
                      autocomplete="name"
                      required
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                      placeholder="e.g. Ali Ahmed"
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 text-slate-900 text-sm outline-hidden transition-all"
                    />
                    <p v-if="formErrors.name" id="name-error" class="mt-1 text-xs text-rose-600 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email Field -->
                  <div>
                    <label for="contact-email" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                      Email Address <span class="text-rose-500">*</span>
                    </label>
                    <input
                      id="contact-email"
                      type="email"
                      v-model="formState.email"
                      maxlength="254"
                      autocomplete="email"
                      required
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                      placeholder="e.g. name@example.com"
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 text-slate-900 text-sm outline-hidden transition-all"
                    />
                    <p v-if="formErrors.email" id="email-error" class="mt-1 text-xs text-rose-600 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <!-- Phone Field (Optional) -->
                  <div>
                    <label for="contact-phone" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="contact-phone"
                      type="tel"
                      v-model="formState.phone"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="e.g. +92 300 1234567"
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 text-slate-900 text-sm outline-hidden transition-all"
                    />
                  </div>

                  <!-- Message Field -->
                  <div>
                    <label for="contact-message" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                      Enquiry Message <span class="text-rose-500">*</span>
                    </label>
                    <textarea
                      id="contact-message"
                      v-model="formState.message"
                      rows="4"
                      maxlength="2000"
                      required
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                      placeholder="Describe your dental concern or preferred appointment time..."
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 text-slate-900 text-sm outline-hidden transition-all resize-y"
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="mt-1 text-xs text-rose-600 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Submit Button -->
                  <div class="pt-2">
                    <button
                      type="submit"
                      :disabled="submitStatus === 'sending'"
                      class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-3.5 rounded-xl font-bold text-white bg-teal-600 hover:bg-teal-700 active:bg-teal-800 disabled:opacity-50 transition-colors shadow-md text-sm min-h-[44px] cursor-pointer"
                    >
                      <UIcon name="i-lucide-send" class="size-4" aria-hidden="true" />
                      <span>Prepare & Send Message</span>
                    </button>
                  </div>

                  <p class="text-[11px] text-slate-400 mt-2">
                    Note: Clicking submit opens your device's email application with your enquiry ready to send.
                  </p>
                </form>
              </div>
            </div>

          </div>

        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-300 border-t border-slate-800 pt-12 pb-24 md:pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 pb-12 border-b border-slate-800">
          
          <!-- Column 1: Brand Info -->
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="size-8 rounded-lg bg-teal-600 text-white flex items-center justify-center font-bold text-lg">
                <UIcon name="i-lucide-activity" class="size-5" aria-hidden="true" />
              </div>
              <span class="text-xl font-bold text-white">{{ title }}</span>
            </div>
            <p class="text-sm text-slate-400 max-w-md leading-relaxed">
              Providing professional dental consultation, patient-focused treatments, and high-standard sanitized care in Korangi, Karachi.
            </p>
            <div class="flex items-center gap-2 text-xs text-teal-400 font-semibold">
              <UIcon name="i-lucide-check-circle" class="size-4" aria-hidden="true" />
              <span>5.0 Star Rated Clinic • Open 7 Days</span>
            </div>
          </div>

          <!-- Column 2: Quick Links -->
          <div class="space-y-3">
            <h3 class="text-xs font-bold uppercase tracking-wider text-white">Quick Navigation</h3>
            <ul class="space-y-2 text-sm">
              <li v-for="link in navLinks" :key="`foot-${link.href}`">
                <a :href="link.href" class="hover:text-teal-300 transition-colors">
                  {{ link.name }}
                </a>
              </li>
            </ul>
          </div>

          <!-- Column 3: Contact Info -->
          <div class="space-y-3">
            <h3 class="text-xs font-bold uppercase tracking-wider text-white">Clinic Details</h3>
            <div class="space-y-2 text-sm text-slate-400">
              <p class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-teal-400 shrink-0 mt-0.5" aria-hidden="true" />
                <span>{{ fullAddress }}</span>
              </p>
              <p class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-teal-400 shrink-0" aria-hidden="true" />
                <a :href="`tel:${phoneTel}`" class="hover:text-white transition-colors">{{ phone }}</a>
              </p>
              <p class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-4 text-teal-400 shrink-0" aria-hidden="true" />
                <span>Open 11 AM – 11 PM Daily</span>
              </p>
            </div>
          </div>

        </div>

        <!-- Bottom Copyright -->
        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>Korangi, Karachi, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 shadow-lg pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3 max-w-md mx-auto">
        <a
          :href="`tel:${phoneTel}`"
          class="flex items-center justify-center gap-2 px-4 py-3 rounded-xl font-bold text-white bg-teal-600 active:bg-teal-700 transition-colors text-sm shadow-xs min-h-[44px]"
        >
          <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
          <span>Call Clinic</span>
        </a>
        <a
          :href="mapsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 px-4 py-3 rounded-xl font-bold text-slate-800 bg-slate-100 hover:bg-slate-200 active:bg-slate-300 transition-colors text-sm border border-slate-300 min-h-[44px]"
        >
          <UIcon name="i-lucide-map-pin" class="size-5 text-teal-600" aria-hidden="true" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
