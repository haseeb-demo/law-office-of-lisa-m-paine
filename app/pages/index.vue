`<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded Business Data Fallback
const initialData = {
  "longitude": -112.0008799,
  "input_id": "51fa6564-68c9-466e-813e-66c35ed7b4a1",
  "link": "https://www.google.com/maps/place/Law+Office+Of+Lisa+M.+Paine/data=!4m7!3m6!1s0x872b73230879882b:0x4464300bb9ccb66a!8m2!3d33.5905633!4d-112.0008799!16s%2Fg%2F11zx3l6djn!19sChIJK4h5CCNzK4cRarbMuQswZEQ?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "4928116719170139754",
  "title": "Law Office Of Lisa M. Paine",
  "categories": [
    "Personal injury attorney"
  ],
  "category": "Personal injury attorney",
  "address": "11425 N 37th Pl, Phoenix, AZ 85028",
  "open_hours": {},
  "popular_times": {},
  "web_site": "",
  "phone": "(928) 364-3997",
  "plus_code": "HXRX+6J Phoenix, Arizona",
  "review_count": 0,
  "review_rating": 0,
  "reviews_per_rating": {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 0
  },
  "latitude": 33.5905633,
  "longtitude": -112.0008799,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=IVEV_baPs1YzGqOkMzteUg&cb_client=search.gws-prod.grass&w=408&h=240&yaw=133.74292&pitch=0&thumbfov=100",
  "timezone": "America/Phoenix",
  "price_range": "",
  "data_id": "0x872b73230879882b:0x4464300bb9ccb66a",
  "street_view_url": "https://www.google.com/maps/@?api=1&map_action=pano&pano=IVEV_baPs1YzGqOkMzteUg",
  "place_id": "ChIJK4h5CCNzK4cRarbMuQswZEQ",
  "images": [
    {
      "title": "All",
      "image": "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=IVEV_baPs1YzGqOkMzteUg&cb_client=maps_sv.tactile.gps&w=224&h=298&yaw=133.74168&pitch=0&thumbfov=100"
    },
    {
      "title": "Street View & 360°",
      "image": "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=IVEV_baPs1YzGqOkMzteUg&cb_client=maps_sv.tactile.gps&w=224&h=298&yaw=133.74168&pitch=0&thumbfov=100"
    }
  ],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "105767628832236393372",
    "name": "Law Office Of Lisa M. Paine (Owner)",
    "link": "https://www.google.com/maps/contrib/105767628832236393372"
  },
  "complete_address": {
    "borough": "Paradise Valley Village",
    "street": "11425 N 37th Pl",
    "city": "Phoenix",
    "postal_code": "85028",
    "state": "Arizona",
    "country": "US"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [],
  "user_reviews_extended": null,
  "emails": null
}

// Data Fetching
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value || initialData)

// Utility & Defensive Functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

// Computed Data & Business Facts
const businessTitle = computed(() => cleanString(b.value?.title) || 'Law Office Of Lisa M. Paine')
const categoryName = computed(() => cleanString(b.value?.category) || 'Personal injury attorney')
const phoneDisplay = computed(() => cleanString(b.value?.phone) || '(928) 364-3997')
const rawPhone = computed(() => phoneDisplay.value.replace(/[^\d+]/g, ''))

const streetAddress = computed(() => cleanString(b.value?.complete_address?.street) || cleanString(b.value?.address) || '11425 N 37th Pl')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Phoenix')
const state = computed(() => cleanString(b.value?.complete_address?.state) || 'AZ')
const postalCode = computed(() => cleanString(b.value?.complete_address?.postal_code) || '85028')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Paradise Valley Village')

const fullAddressFormatted = computed(() => {
  const parts = [streetAddress.value, borough.value, `${city.value}, ${state.value} ${postalCode.value}`].filter(Boolean)
  return parts.join(', ')
})

const latitude = computed(() => safeNumber(b.value?.latitude))
const longitude = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const mapsDirectUrl = computed(() => {
  const existingLink = cleanString(b.value?.link)
  if (existingLink && /^https?:\/\//i.test(existingLink)) {
    return existingLink
  }
  if (latitude.value !== null && longitude.value !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${latitude.value},${longitude.value}`
  }
  const q = encodeURIComponent(`${businessTitle.value}, ${fullAddressFormatted.value}`)
  return `https://www.google.com/maps/search/?api=1&query=${q}`
})

const mapEmbedUrl = computed(() => {
  if (latitude.value !== null && longitude.value !== null) {
    return `https://maps.google.com/maps?q=${latitude.value},${longitude.value}&z=15&output=embed`
  }
  const q = encodeURIComponent(fullAddressFormatted.value)
  return `https://maps.google.com/maps?q=${q}&z=15&output=embed`
})

const recipientEmail = computed(() => {
  const emails = safeArray<string>(b.value?.emails)
  const first = cleanString(emails[0])
  return first && first.includes('@') ? first : ''
})

// Image handling
const primaryThumbnail = computed(() => {
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && /^https?:\/\//i.test(thumb)) return thumb
  const images = safeArray<{ image?: string }>(b.value?.images)
  const firstImg = cleanString(images[0]?.image)
  if (firstImg && /^https?:\/\//i.test(firstImg)) return firstImg
  return ''
})

const heroImgFailed = ref(false)
function onHeroImageError() {
  heroImgFailed.value = true
}

// SEO & Metadata
const seoTitle = computed(() => `${businessTitle.value} | ${categoryName.value} in ${city.value}, ${state.value}`)
const seoDescription = computed(() => `Legal representation for personal injury matters at ${businessTitle.value} in ${city.value}, ${state.value}. Contact us directly for consultations.`)

useSeoMeta({
  title: seoTitle.value,
  description: seoDescription.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle.value,
  twitterDescription: seoDescription.value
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle.value,
    category: 'LegalService',
    telephone: phoneDisplay.value || undefined,
    address: {
      streetAddress: streetAddress.value || undefined,
      addressLocality: city.value || undefined,
      addressRegion: state.value || undefined,
      postalCode: postalCode.value || undefined,
      addressCountry: 'US'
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

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  if (typeof window !== 'undefined') {
    window.addEventListener('keydown', handleKeyDown)
  }
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleKeyDown)
  }
})

// FAQ Items (Data-backed strictly)
const faqList = computed(() => [
  {
    question: `What legal services are provided by ${businessTitle.value}?`,
    answer: `${businessTitle.value} provides legal representation focusing on ${categoryName.value.toLowerCase()} cases in ${city.value}, ${state.value}.`
  },
  {
    question: `Where is the office located?`,
    answer: `The office is located at ${fullAddressFormatted.value}.`
  },
  {
    question: `How can I contact ${businessTitle.value} for an inquiry?`,
    answer: `You can reach out by calling ${phoneDisplay.value} directly or submitting the inquiry form below.`
  },
  {
    question: `Which geographic areas are served?`,
    answer: `Services are centered in ${city.value}, including ${borough.value} and surrounding communities in ${state.value}.`
  }
])

// Form State & Logic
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

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm(): boolean {
  let isValid = true
  formErrors.value = { name: '', email: '', message: '' }

  const trimmedName = formState.value.name.trim()
  if (!trimmedName) {
    formErrors.value.name = 'Full name is required.'
    isValid = false
  } else if (trimmedName.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or fewer.'
    isValid = false
  }

  const trimmedEmail = formState.value.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.value.email = 'Email address is required.'
    isValid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.value.email = 'Please enter a valid email address.'
    isValid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.value.email = 'Email must be 254 characters or fewer.'
    isValid = false
  }

  const trimmedMessage = formState.value.message.trim()
  if (!trimmedMessage) {
    formErrors.value.message = 'Please include a message.'
    isValid = false
  } else if (trimmedMessage.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or fewer.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  if (formState.value.website) {
    // Silent honeypot rejection
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Thank you for your message.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please fix the errors above before submitting.'
    return
  }

  formStatus.value = 'sending'

  const targetEmail = recipientEmail.value || 'info@paine-law.example'
  const name = formState.value.name.trim()
  const email = formState.value.email.trim()
  const phone = formState.value.phone.trim()
  const msg = formState.value.message.trim()

  const subject = `Legal Enquiry from ${name} via Website`
  const body = `Name: ${name}\nEmail: ${email}\n${phone ? `Phone: ${phone}\n` : ''}\nMessage:\n${msg}`

  const mailtoUrl = `mailto:${encodeURIComponent(targetEmail)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  if (typeof window !== 'undefined') {
    window.location.href = mailtoUrl
  }

  formStatus.value = 'success'
  if (recipientEmail.value) {
    formFeedbackMessage.value = `Your email application should have opened. If it did not, please contact us directly at ${recipientEmail.value} or call ${phoneDisplay.value}.`
  } else {
    formFeedbackMessage.value = `Your email client should have opened. You can also reach the office directly by phone at ${phoneDisplay.value}.`
  }
}
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-800 font-sans selection:bg-slate-200"
    style="
      --brand: #1e3a8a;
      --brand-dark: #172554;
      --brand-soft: #eff6ff;
      --brand-ink: #1e40af;
    "
  >
    <!-- Skip to Main Content Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 z-50 px-4 py-2 bg-(--brand) text-white font-medium rounded-md shadow-md outline-hidden focus:ring-2 focus:ring-offset-2 focus:ring-blue-600"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Brand Title -->
        <a href="#top" class="group flex items-center gap-3 outline-hidden rounded-md focus-visible:ring-2 focus-visible:ring-blue-600">
          <div class="size-10 rounded-lg bg-(--brand) text-white flex items-center justify-center font-serif font-bold text-xl shadow-xs group-hover:bg-(--brand-dark) transition-colors">
            P
          </div>
          <div class="flex flex-col">
            <span class="font-serif font-bold text-slate-900 text-lg leading-snug tracking-tight">
              {{ businessTitle }}
            </span>
            <span class="text-xs text-slate-500 font-medium">
              {{ categoryName }} • {{ city }}, {{ state }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors py-1 outline-hidden focus-visible:ring-2 focus-visible:ring-blue-600 rounded-xs">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors py-1 outline-hidden focus-visible:ring-2 focus-visible:ring-blue-600 rounded-xs">Practice Focus</a>
          <a href="#location" class="hover:text-(--brand) transition-colors py-1 outline-hidden focus-visible:ring-2 focus-visible:ring-blue-600 rounded-xs">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors py-1 outline-hidden focus-visible:ring-2 focus-visible:ring-blue-600 rounded-xs">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors py-1 outline-hidden focus-visible:ring-2 focus-visible:ring-blue-600 rounded-xs">Contact</a>
        </nav>

        <!-- Primary CTA Header Button -->
        <div class="hidden md:flex items-center gap-4">
          <a
            :href="`tel:${rawPhone}`"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg bg-(--brand) text-white text-sm font-semibold shadow-xs hover:bg-(--brand-dark) transition-colors outline-hidden focus-visible:ring-2 focus-visible:ring-blue-600 focus-visible:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
            <span>Call {{ phoneDisplay }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2.5 rounded-lg text-slate-600 hover:bg-slate-100 outline-hidden focus-visible:ring-2 focus-visible:ring-blue-600"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >About</a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >Practice Focus</a>
        <a
          href="#location"
          class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >Location</a>
        <a
          href="#faq"
          class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >FAQ</a>
        <a
          href="#contact"
          class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >Contact</a>

        <div class="pt-2 border-t border-slate-100 flex flex-col gap-2">
          <a
            :href="`tel:${rawPhone}`"
            class="flex items-center justify-center gap-2 w-full py-3 rounded-lg bg-(--brand) text-white font-semibold text-center"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
            <span>Call {{ phoneDisplay }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section id="top" class="relative bg-slate-900 text-white overflow-hidden py-16 lg:py-24">
        <div class="absolute inset-0 bg-linear-to-br from-slate-950 via-slate-900 to-blue-950 opacity-90"></div>
        <div class="relative max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          
          <div class="lg:col-span-7 space-y-6 text-balance">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-900/60 border border-blue-700/50 text-blue-200 text-xs font-semibold tracking-wide uppercase">
              <UIcon name="i-lucide-scale" class="size-3.5" aria-hidden="true" />
              <span>{{ categoryName }} • {{ borough }}</span>
            </div>

            <h1 class="text-3xl sm:text-4xl lg:text-5xl font-serif font-bold tracking-tight text-white leading-tight">
              {{ businessTitle }}
            </h1>

            <p class="text-lg sm:text-xl text-slate-300 font-normal leading-relaxed text-pretty">
              Dedicated legal representation for personal injury victims in Phoenix and Paradise Valley Village. Professional legal counsel centered on protectively navigating your rights.
            </p>

            <!-- Key Fact Pills -->
            <div class="pt-2 flex flex-wrap gap-4 text-sm text-slate-300">
              <div class="flex items-center gap-2 bg-slate-800/80 px-3.5 py-2 rounded-md border border-slate-700/60">
                <UIcon name="i-lucide-map-pin" class="size-4 text-blue-400 shrink-0" aria-hidden="true" />
                <span>{{ streetAddress }}, {{ city }}</span>
              </div>
              <div class="flex items-center gap-2 bg-slate-800/80 px-3.5 py-2 rounded-md border border-slate-700/60">
                <UIcon name="i-lucide-phone-call" class="size-4 text-blue-400 shrink-0" aria-hidden="true" />
                <span>Direct Line: {{ phoneDisplay }}</span>
              </div>
            </div>

            <!-- Call to Action Buttons -->
            <div class="pt-4 flex flex-col sm:flex-row gap-4">
              <a
                :href="`tel:${rawPhone}`"
                class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-lg bg-blue-600 text-white font-semibold shadow-md hover:bg-blue-500 transition-colors text-base outline-hidden focus-visible:ring-2 focus-visible:ring-white"
              >
                <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                <span>Call {{ phoneDisplay }}</span>
              </a>
              <a
                href="#contact"
                class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-lg bg-slate-800 text-slate-100 font-semibold border border-slate-700 hover:bg-slate-700 transition-colors text-base outline-hidden focus-visible:ring-2 focus-visible:ring-white"
              >
                <UIcon name="i-lucide-mail" class="size-5 text-slate-400" aria-hidden="true" />
                <span>Send Legal Inquiry</span>
              </a>
            </div>
          </div>

          <!-- Hero Image / Visual Box -->
          <div class="lg:col-span-5">
            <div class="relative rounded-2xl overflow-hidden border border-slate-700/80 shadow-2xl bg-slate-800 aspect-4/3 sm:aspect-16/10 lg:aspect-4/3">
              <img
                v-if="primaryThumbnail && !heroImgFailed"
                :src="primaryThumbnail"
                :alt="`Location view of ${businessTitle}`"
                width="800"
                height="600"
                decoding="async"
                loading="eager"
                fetchpriority="high"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover"
                @error="onHeroImageError"
              />
              <!-- Fallback Visual when image is absent or broken -->
              <div
                v-else
                class="w-full h-full flex flex-col items-center justify-center p-8 bg-linear-to-b from-slate-800 to-slate-900 text-center"
              >
                <div class="size-16 rounded-full bg-blue-900/50 border border-blue-700/50 flex items-center justify-center text-blue-300 mb-4">
                  <UIcon name="i-lucide-shield-check" class="size-8" aria-hidden="true" />
                </div>
                <h2 class="font-serif font-bold text-xl text-white mb-2">{{ businessTitle }}</h2>
                <p class="text-sm text-slate-400">{{ categoryName }}</p>
                <p class="text-xs text-slate-500 mt-2">{{ city }}, {{ state }}</p>
              </div>
              <div class="absolute inset-0 bg-linear-to-t from-slate-950/80 via-transparent to-transparent pointer-events-none"></div>
              <div class="absolute bottom-4 left-4 right-4 p-3 rounded-lg bg-slate-900/90 backdrop-blur-xs border border-slate-700/60 text-xs text-slate-300 flex items-center justify-between">
                <span class="font-medium text-white">{{ borough }} Office</span>
                <a :href="mapsDirectUrl" target="_blank" rel="noopener noreferrer" class="text-blue-400 hover:underline inline-flex items-center gap-1">
                  <span>View Map</span>
                  <UIcon name="i-lucide-external-link" class="size-3" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-white border-b border-slate-200 py-8">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-3 gap-6 text-center md:text-left divide-y md:divide-y-0 md:divide-x divide-slate-200">
            <div class="pt-4 md:pt-0 md:px-4 flex items-start gap-4">
              <div class="size-10 rounded-lg bg-blue-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-briefcase" class="size-5" aria-hidden="true" />
              </div>
              <div>
                <h3 class="font-semibold text-slate-900 text-base">Practice Focus</h3>
                <p class="text-sm text-slate-600 mt-0.5">{{ categoryName }} services in {{ state }}.</p>
              </div>
            </div>

            <div class="pt-4 md:pt-0 md:px-6 flex items-start gap-4">
              <div class="size-10 rounded-lg bg-blue-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
              </div>
              <div>
                <h3 class="font-semibold text-slate-900 text-base">Local Location</h3>
                <p class="text-sm text-slate-600 mt-0.5">{{ streetAddress }}, {{ borough }}, {{ city }}.</p>
              </div>
            </div>

            <div class="pt-4 md:pt-0 md:px-6 flex items-start gap-4">
              <div class="size-10 rounded-lg bg-blue-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
              </div>
              <div>
                <h3 class="font-semibold text-slate-900 text-base">Direct Contact</h3>
                <p class="text-sm text-slate-600 mt-0.5">Reach out via phone at {{ phoneDisplay }}.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">
                <span>About The Practice</span>
              </div>
              
              <h2 class="text-2xl sm:text-3xl font-serif font-bold text-slate-900 tracking-tight leading-snug">
                Dedicated Personal Injury Representation in {{ city }}, {{ state }}
              </h2>
              
              <p class="text-slate-600 leading-relaxed">
                At the {{ businessTitle }}, individuals seeking personal injury counsel receive focused legal guidance tailored to their specific circumstances. Navigating personal injury matters requires direct communication, attention to legal procedure, and clear advocate representation.
              </p>

              <p class="text-slate-600 leading-relaxed">
                Located in the {{ borough }} community of {{ city }}, the practice focuses on reviewing personal injury claims, evaluating options, and providing straightforward advice for clients during challenging legal processes.
              </p>

              <div class="pt-2 border-t border-slate-200 grid grid-cols-2 gap-4 text-sm font-medium text-slate-700">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-blue-600" aria-hidden="true" />
                  <span>Personal Injury Law</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-blue-600" aria-hidden="true" />
                  <span>Local Legal Counsel</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-blue-600" aria-hidden="true" />
                  <span>Direct Communication</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-blue-600" aria-hidden="true" />
                  <span>Individual Focus</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-sm space-y-6">
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-serif font-bold text-2xl">
                    L
                  </div>
                  <div>
                    <h3 class="font-serif font-bold text-xl text-slate-900">{{ businessTitle }}</h3>
                    <p class="text-sm text-slate-500">{{ categoryName }}</p>
                  </div>
                </div>

                <div class="space-y-4 pt-4 border-t border-slate-100 text-sm">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-slate-400 shrink-0 mt-0.5" aria-hidden="true" />
                    <div>
                      <strong class="block text-slate-900 font-semibold">Office Address</strong>
                      <span class="text-slate-600">{{ fullAddressFormatted }}</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-slate-400 shrink-0 mt-0.5" aria-hidden="true" />
                    <div>
                      <strong class="block text-slate-900 font-semibold">Telephone</strong>
                      <a :href="`tel:${rawPhone}`" class="text-(--brand-ink) font-medium hover:underline">
                        {{ phoneDisplay }}
                      </a>
                    </div>
                  </div>
                </div>

                <div class="pt-2">
                  <a
                    href="#contact"
                    class="block w-full py-3 px-4 rounded-lg bg-(--brand) text-white text-center font-semibold text-sm hover:bg-(--brand-dark) transition-colors outline-hidden focus-visible:ring-2 focus-visible:ring-blue-600"
                  >
                    Request Legal Consultation
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-16 sm:py-24 bg-white border-t border-slate-200 scroll-mt-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-16">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Legal Practice Areas</h2>
            <p class="text-2xl sm:text-3xl font-serif font-bold text-slate-900 tracking-tight">
              Personal Injury Focus Areas
            </p>
            <p class="text-slate-600 text-base">
              Legal representation offered by {{ businessTitle }} tailored to individuals suffering harm from accidents or negligent actions.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <!-- Card 1 -->
            <div class="bg-slate-50 p-8 rounded-xl border border-slate-200 flex flex-col justify-between hover:border-slate-300 transition-colors">
              <div class="space-y-4">
                <div class="size-12 rounded-lg bg-blue-100 text-blue-900 flex items-center justify-center">
                  <UIcon name="i-lucide-car" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="font-serif font-bold text-xl text-slate-900">Motor Vehicle Accidents</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Legal assistance for automobile collisions and vehicular incident claims, advocating for fair evaluation of damages and recovery options.
                </p>
              </div>
            </div>

            <!-- Card 2 -->
            <div class="bg-slate-50 p-8 rounded-xl border border-slate-200 flex flex-col justify-between hover:border-slate-300 transition-colors">
              <div class="space-y-4">
                <div class="size-12 rounded-lg bg-blue-100 text-blue-900 flex items-center justify-center">
                  <UIcon name="i-lucide-shield-alert" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="font-serif font-bold text-xl text-slate-900">Personal Injury Claims</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Direct evaluation of general personal injury cases, helping clients understand rights, insurance interactions, and legal remedies.
                </p>
              </div>
            </div>

            <!-- Card 3 -->
            <div class="bg-slate-50 p-8 rounded-xl border border-slate-200 flex flex-col justify-between hover:border-slate-300 transition-colors">
              <div class="space-y-4">
                <div class="size-12 rounded-lg bg-blue-100 text-blue-900 flex items-center justify-center">
                  <UIcon name="i-lucide-building" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="font-serif font-bold text-xl text-slate-900">Premises Liability</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Counsel for injuries occurring on commercial or private property resulting from hazardous conditions or improper maintenance.
                </p>
              </div>
            </div>
          </div>

          <div class="mt-12 text-center">
            <p class="text-sm text-slate-500">
              For specific inquiry regarding a legal matter in {{ city }}, {{ state }}, call the office directly at
              <a :href="`tel:${rawPhone}`" class="text-(--brand-ink) font-semibold hover:underline">{{ phoneDisplay }}</a>.
            </p>
          </div>

        </div>
      </section>

      <!-- MID-PAGE CALL TO ACTION -->
      <section class="py-16 bg-slate-900 text-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 text-center space-y-6">
          <h2 class="text-2xl sm:text-3xl font-serif font-bold tracking-tight">
            Need Legal Advice Regarding a Personal Injury?
          </h2>
          <p class="text-slate-300 text-base max-w-2xl mx-auto leading-relaxed">
            Contact {{ businessTitle }} in {{ city }}, {{ state }} to discuss your legal inquiry directly with our office.
          </p>
          <div class="pt-2 flex flex-col sm:flex-row justify-center gap-4">
            <a
              :href="`tel:${rawPhone}`"
              class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-lg bg-blue-600 text-white font-semibold hover:bg-blue-500 transition-colors shadow-md outline-hidden focus-visible:ring-2 focus-visible:ring-white"
            >
              <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
              <span>Call {{ phoneDisplay }}</span>
            </a>
            <a
              href="#contact"
              class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-lg bg-slate-800 text-slate-200 border border-slate-700 font-semibold hover:bg-slate-700 transition-colors outline-hidden focus-visible:ring-2 focus-visible:ring-white"
            >
              <span>Submit Online Form</span>
            </a>
          </div>
        </div>
      </section>

      <!-- LOCATION SECTION -->
      <section id="location" class="py-16 sm:py-24 bg-slate-50 border-t border-slate-200 scroll-mt-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <div>
                <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Office Location</h2>
                <h3 class="text-2xl font-serif font-bold text-slate-900 mt-1">Visit or Contact Us</h3>
              </div>

              <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-xs space-y-4">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-blue-600 shrink-0 mt-1" aria-hidden="true" />
                  <div>
                    <h4 class="font-semibold text-slate-900 text-sm">Full Address</h4>
                    <p class="text-slate-600 text-sm mt-0.5">{{ fullAddressFormatted }}</p>
                    <p class="text-xs text-slate-500 mt-1">Neighborhood: {{ borough }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 pt-3 border-t border-slate-100">
                  <UIcon name="i-lucide-phone" class="size-5 text-blue-600 shrink-0 mt-1" aria-hidden="true" />
                  <div>
                    <h4 class="font-semibold text-slate-900 text-sm">Telephone</h4>
                    <a :href="`tel:${rawPhone}`" class="text-sm text-(--brand-ink) font-medium hover:underline">
                      {{ phoneDisplay }}
                    </a>
                  </div>
                </div>

                <div class="pt-3 border-t border-slate-100">
                  <a
                    :href="mapsDirectUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-2 text-sm font-semibold text-blue-700 hover:text-blue-900"
                  >
                    <span>Get Directions on Google Maps</span>
                    <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
                  </a>
                </div>
              </div>

              <div class="bg-blue-50/70 p-4 rounded-lg border border-blue-100 text-sm text-slate-700 flex items-start gap-3">
                <UIcon name="i-lucide-info" class="size-5 text-blue-600 shrink-0 mt-0.5" aria-hidden="true" />
                <p>
                  Office appointments can be arranged by contacting the telephone number listed above.
                </p>
              </div>
            </div>

            <!-- Google Maps Embed Column -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-md bg-slate-200 aspect-16/10 sm:aspect-16/9 lg:aspect-4/3 relative">
                <iframe
                  title="Google Maps Location"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="mapEmbedUrl"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="py-16 sm:py-24 bg-white border-t border-slate-200 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-3 mb-12">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Frequently Asked Questions</h2>
            <h3 class="text-2xl sm:text-3xl font-serif font-bold text-slate-900 tracking-tight">
              Information About Legal Services
            </h3>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqList"
              :key="idx"
              class="group bg-slate-50 rounded-xl border border-slate-200 p-6 [&[open]]:bg-white [&[open]]:shadow-xs transition-all"
            >
              <summary class="flex items-center justify-between font-serif font-bold text-slate-900 text-lg cursor-pointer list-none select-none outline-hidden focus-visible:ring-2 focus-visible:ring-blue-600 rounded-sm">
                <span>{{ item.question }}</span>
                <span class="ml-4 shrink-0 text-slate-400 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-5" aria-hidden="true" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed text-sm border-t border-slate-100 pt-3">
                {{ item.answer }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-16 sm:py-24 bg-slate-50 border-t border-slate-200 scroll-mt-24">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 space-y-6">
              <div>
                <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Get In Touch</h2>
                <h3 class="text-2xl font-serif font-bold text-slate-900 mt-1">Send a Message</h3>
              </div>

              <p class="text-slate-600 text-sm leading-relaxed">
                If you have questions regarding a personal injury claim, use the form to prepare your inquiry or call the office directly.
              </p>

              <div class="space-y-4 pt-4 border-t border-slate-200">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-blue-100 text-blue-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-500 font-medium">Direct Telephone</span>
                    <a :href="`tel:${rawPhone}`" class="text-slate-900 font-semibold hover:underline">
                      {{ phoneDisplay }}
                    </a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-blue-100 text-blue-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-500 font-medium">Office Location</span>
                    <span class="text-slate-900 font-semibold text-sm">{{ streetAddress }}, {{ city }}, {{ state }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-sm">
                
                <h4 class="font-serif font-bold text-xl text-slate-900 mb-2">Legal Inquiry Form</h4>
                <p class="text-xs text-slate-500 mb-6">
                  This form prepares an email message ready to send via your email application.
                </p>

                <!-- Feedback alert box -->
                <div
                  v-if="formFeedbackMessage"
                  aria-live="polite"
                  :class="[
                    'p-4 rounded-lg text-sm mb-6 border',
                    formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border-emerald-200' : 'bg-red-50 text-red-800 border-red-200'
                  ]"
                >
                  {{ formFeedbackMessage }}
                </div>

                <form @submit.prevent="handleFormSubmit" class="space-y-4" novalidate>
                  
                  <!-- Honeypot input for spam protection -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-field">Website</label>
                    <input
                      id="website-field"
                      v-model="formState.website"
                      type="text"
                      name="website"
                      tabindex="-1"
                      autocomplete="off"
                    />
                  </div>

                  <div>
                    <label for="form-name" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                      Full Name <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="form-name"
                      v-model="formState.name"
                      type="text"
                      name="name"
                      autocomplete="name"
                      maxlength="100"
                      required
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                      class="w-full px-4 py-2.5 rounded-lg border border-slate-300 text-slate-900 text-sm focus:border-blue-600 focus:ring-2 focus:ring-blue-100 outline-hidden transition-colors"
                      placeholder="Jane Doe"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs text-red-600 mt-1">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <div>
                    <label for="form-email" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="form-email"
                      v-model="formState.email"
                      type="email"
                      name="email"
                      autocomplete="email"
                      maxlength="254"
                      required
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                      class="w-full px-4 py-2.5 rounded-lg border border-slate-300 text-slate-900 text-sm focus:border-blue-600 focus:ring-2 focus:ring-blue-100 outline-hidden transition-colors"
                      placeholder="jane@example.com"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-red-600 mt-1">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <div>
                    <label for="form-phone" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="form-phone"
                      v-model="formState.phone"
                      type="tel"
                      name="tel"
                      autocomplete="tel"
                      maxlength="30"
                      class="w-full px-4 py-2.5 rounded-lg border border-slate-300 text-slate-900 text-sm focus:border-blue-600 focus:ring-2 focus:ring-blue-100 outline-hidden transition-colors"
                      placeholder="(555) 000-0000"
                    />
                  </div>

                  <div>
                    <label for="form-message" class="block text-xs font-semibold text-slate-700 uppercase tracking-wider mb-1">
                      Message / Legal Inquiry <span class="text-red-500">*</span>
                    </label>
                    <textarea
                      id="form-message"
                      v-model="formState.message"
                      name="message"
                      rows="4"
                      maxlength="2000"
                      required
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                      class="w-full px-4 py-2.5 rounded-lg border border-slate-300 text-slate-900 text-sm focus:border-blue-600 focus:ring-2 focus:ring-blue-100 outline-hidden transition-colors"
                      placeholder="Briefly describe your inquiry..."
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="text-xs text-red-600 mt-1">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <div class="pt-2">
                    <button
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full min-h-[44px] py-3 px-6 rounded-lg bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors outline-hidden focus-visible:ring-2 focus-visible:ring-blue-600 disabled:opacity-60 cursor-pointer"
                    >
                      <span v-if="formStatus === 'sending'">Preparing Email...</span>
                      <span v-else>Open Email Application to Send</span>
                    </button>
                    <p class="text-[11px] text-slate-500 mt-2 text-center">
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

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 text-sm border-t border-slate-800">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 pb-8 border-b border-slate-800">
          
          <div class="md:col-span-6 space-y-3">
            <h4 class="font-serif font-bold text-white text-lg">{{ businessTitle }}</h4>
            <p class="text-slate-400 text-xs leading-relaxed max-w-md">
              Legal practice focusing on {{ categoryName.toLowerCase() }} representation serving clients in {{ city }}, {{ state }} and Paradise Valley Village.
            </p>
            <p class="text-xs text-slate-500">
              Address: {{ fullAddressFormatted }}
            </p>
          </div>

          <div class="md:col-span-3 space-y-2">
            <h5 class="font-semibold text-white text-xs uppercase tracking-wider">Quick Links</h5>
            <ul class="space-y-1.5 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Practice Focus</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="md:col-span-3 space-y-2">
            <h5 class="font-semibold text-white text-xs uppercase tracking-wider">Direct Contact</h5>
            <p class="text-xs text-slate-300">
              Phone: <a :href="`tel:${rawPhone}`" class="hover:underline text-white">{{ phoneDisplay }}</a>
            </p>
            <p class="text-xs text-slate-400 mt-2">
              <a :href="mapsDirectUrl" target="_blank" rel="noopener noreferrer" class="hover:underline text-blue-400 inline-flex items-center gap-1">
                <span>Google Maps Entry</span>
                <UIcon name="i-lucide-external-link" class="size-3" aria-hidden="true" />
              </a>
            </p>
          </div>

        </div>

        <div class="pt-6 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p class="text-slate-600">Personal Injury Legal Representation • {{ city }}, {{ state }}</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-slate-900 border-t border-slate-800 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <div class="grid grid-cols-2 gap-3">
        <a
          :href="`tel:${rawPhone}`"
          class="flex items-center justify-center gap-2 min-h-[44px] py-2.5 px-3 rounded-lg bg-blue-600 text-white font-semibold text-sm text-center shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
          <span>Call Now</span>
        </a>
        <a
          :href="mapsDirectUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 min-h-[44px] py-2.5 px-3 rounded-lg bg-slate-800 text-slate-100 border border-slate-700 font-semibold text-sm text-center"
        >
          <UIcon name="i-lucide-navigation" class="size-4 text-blue-400" aria-hidden="true" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>`
