<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: apiData } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  longitude: 67.037724,
  latitude: 24.8686243,
  title: "Taha Dental Clinic",
  categories: ["Dental clinic"],
  category: "Dental clinic",
  address: "Central Jacob Lines Karachi, 74400, Pakistan",
  open_hours: {
    Friday: ["10 AM–8 PM"],
    Monday: ["10 AM–8 PM"],
    Saturday: ["10 AM–8 PM"],
    Sunday: ["10 AM–2 PM"],
    Thursday: ["10 AM–8 PM"],
    Tuesday: ["10 AM–8 PM"],
    Wednesday: ["10 AM–8 PM"]
  },
  web_site: "",
  phone: "+92 21 32787653",
  plus_code: "V29Q+C3 Central Jacob Lines, Karachi, Pakistan",
  review_count: 14,
  review_rating: 4.5,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfAfDsroEZECeZAX74mH5QoTy9f3bRs0x5YWdAfiEVcBWKKEiqNy2vPwAzX6fafLNJRBQuPub7XJFnM46ons0bGcUhR6ajQ-SmZbSk5ZLKOXeEVb8jiq0_WFBzjnCw1OpX9F7KP4A=w408-h543-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "Central Jacob Lines",
    street: "",
    city: "Karachi",
    postal_code: "74400",
    state: "",
    country: "PK"
  },
  owner: {
    name: "Taha Dental Clinic (Owner)"
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: false }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Parwaiz Akhter",
      Rating: 3,
      Description: "It's a dental clinic located on Nizami Road, Jacob line area. They provide various dental related services like treatment, whitening, polishing and medicine etc.",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLc7I9VPrwHKyxN1BdyAqr-I38NQTVYXMLIwGvHmF1Q8MAWaGCZMHMAlr0xJKzRcWgKiFheC1sG5lpqphA-uHcvnh5Ea0S75FCZsO1r1ZeBhQxNz5n2KCxa9AhoAb8EBXkhZhQrAkQ=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLdCfI5sFYgwFpnVfp-D-j727UF_Sw-mfhPVoGo5vFPg29WmJC55yjc_H7EHmZYsB525Rbbw5WTBXVSgHnFwvKYcYGMFKGxImY02jieLVA3LFA86MigWK4AztaueHN41vW9CG64I=k-no"
      ],
      published_at: "2022-11-08T19:55:48.612456Z"
    },
    {
      Name: "Faysal Kath",
      Rating: 5,
      Description: "Dr. Akram, one of the most experienced doctor with very minimal fees. Location is quite weird, but doctor is great.",
      Images: null,
      published_at: "2019-09-03T08:17:13.530823Z"
    },
    {
      Name: "Sabila Maryam",
      Rating: 4,
      Description: "Good experience..it opens on sat and Sundays also ..so it's coming nvinient to go there",
      Images: null,
      published_at: "2022-12-29T18:08:43.205408Z"
    },
    {
      Name: "Ume Aimen",
      Rating: 5,
      Description: "Clean environment, satisfied",
      Images: null,
      published_at: "2022-11-21T11:16:37.423918Z"
    },
    {
      Name: "Narmeen Salaar",
      Rating: 5,
      Description: "Dr.akram is best dentist. He is very sincere to his work. I did my permanent capping treatment from him.",
      Images: null,
      published_at: "2026-12-05T12:46:42.020234Z"
    }
  ]
}

const b = computed(() => apiData.value || fallbackData)

useSeoMeta({
  title: computed(() => `${b.value?.title || 'Taha Dental Clinic'} | Dental Clinic in Karachi`),
  description: computed(() => `Professional dental care services in Central Jacob Lines, Karachi. Experienced dental treatments, clean environment, and patient-focused care. Rated ${b.value?.review_rating || 4.5} stars.`),
  ogTitle: computed(() => `${b.value?.title || 'Taha Dental Clinic'} | Dental Clinic in Karachi`),
  ogDescription: computed(() => `Professional dental care services in Karachi. Rated ${b.value?.review_rating || 4.5} stars by our patients.`),
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: computed(() => `${b.value?.title || 'Taha Dental Clinic'} | Dental Clinic in Karachi`),
  twitterDescription: computed(() => `Professional dental care services in Karachi. Rated ${b.value?.review_rating || 4.5} stars by our patients.`)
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

useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title || 'Taha Dental Clinic',
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || b.value?.address || '',
      addressLocality: b.value?.complete_address?.city || 'Karachi',
      postalCode: b.value?.complete_address?.postal_code || '74400',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 24.8686243,
      longitude: b.value?.longitude || 67.037724
    },
    priceRange: '$$',
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '10:00',
        closes: '20:00'
      },
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Sunday'],
        opens: '10:00',
        closes: '14:00'
      }
    ]
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const todayDayName = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDayName.value = days[new Date().getDay()]
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website.trim() !== '') {
    // Honeypot triggered
    formStatus.value = 'success'
    formMessage.value = 'Thank you for your enquiry. We will get back to you shortly.'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const phone = contactForm.value.phone.trim()
  const message = contactForm.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields (Name, Email, Message).'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formStatus.value = 'error'
    formMessage.value = 'One or more fields exceed maximum allowed length.'
    return
  }

  const recipientEmail = 'info@tahadentalclinic.example' // fallback structured mailto
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const bodyText = `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  const mailtoUrl = `mailto:${recipientEmail}?subject=${subject}&body=${encodeURIComponent(bodyText)}`

  formStatus.value = 'success'
  formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${recipientEmail}.`

  window.location.href = mailtoUrl
}

const servicesList = [
  {
    title: 'General Dental Treatment',
    description: 'Comprehensive dental checkups, diagnostics, fillings, and preventive care to maintain oral health.',
    icon: 'i-lucide-stethoscope'
  },
  {
    title: 'Teeth Whitening & Polishing',
    description: 'Professional cosmetic polishing and whitening solutions designed to restore your bright, confident smile.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Permanent Capping & Crowns',
    description: 'Durable and natural-looking permanent dental capping and restorative crown treatments.',
    icon: 'i-lucide-shield-plus'
  },
  {
    title: 'Patient-Centered Care',
    description: 'Dedicated treatments performed with careful attention, patient comfort, and reliable clinical standards.',
    icon: 'i-lucide-heart-handshake'
  }
]

const galleryImages = computed(() => {
  const images: string[] = []
  if (b.value?.thumbnail) {
    images.push(b.value.thumbnail)
  }
  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  for (const review of reviews) {
    if (Array.isArray(review?.Images)) {
      for (const img of review.Images) {
        if (typeof img === 'string' && img.trim()) {
          images.push(img)
        }
      }
    }
  }
  return Array.from(new Set(images)).slice(0, 9)
})

const reviewsList = computed(() => {
  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return reviews.filter(r => typeof r?.Description === 'string' && r.Description.trim().length > 0)
})

const faqs = [
  {
    question: 'What are your operating hours?',
    answer: 'We are open Monday through Saturday from 10:00 AM to 8:00 PM, and on Sundays from 10:00 AM to 2:00 PM.'
  },
  {
    question: 'Where is the clinic located?',
    answer: 'We are located at Central Jacob Lines, near Nizami Road, Karachi, 74400, Pakistan.'
  },
  {
    question: 'Do I need an appointment before visiting?',
    answer: 'While walk-ins are welcomed depending on availability, booking ahead via phone or enquiry ensures prompt attention.'
  },
  {
    question: 'What dental services are offered?',
    answer: 'We provide various dental treatments including general checkups, teeth whitening, professional polishing, and permanent capping/crowns.'
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip to content link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900 shadow-md">
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-600 rounded-lg p-1">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg shadow-xs transition-transform group-hover:scale-105">
            <UIcon name="i-lucide-activity" class="size-6" />
          </div>
          <div>
            <span class="font-bold text-lg sm:text-xl tracking-tight text-slate-900 block leading-tight">
              {{ b?.title || 'Taha Dental Clinic' }}
            </span>
            <span class="text-xs font-medium text-slate-500 uppercase tracking-wider block">
              {{ b?.category || 'Dental Clinic' }}
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a
            v-if="b?.phone"
            :href="`tel:${b.phone}`"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl border border-slate-200 text-slate-700 font-medium hover:border-slate-300 hover:bg-slate-50 transition-all text-sm"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a
            href="#contact"
            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-all shadow-sm text-sm"
          >
            <span>Book Appointment</span>
            <UIcon name="i-lucide-arrow-right" class="size-4" />
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-xl text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div
        v-if="mobileMenuOpen"
        id="mobile-navigation"
        class="md:hidden border-b border-slate-100 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a
          href="#about"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a
          href="#gallery"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          Gallery
        </a>
        <a
          href="#reviews"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a
          href="#hours"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          Hours
        </a>
        <a
          href="#location"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          Location
        </a>
        <a
          href="#faq"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50"
          @click="mobileMenuOpen = false"
        >
          FAQ
        </a>
        <div class="pt-3 border-t border-slate-100 flex flex-col gap-2">
          <a
            v-if="b?.phone"
            :href="`tel:${b.phone}`"
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl border border-slate-200 text-slate-700 font-medium"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a
            href="#contact"
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-(--brand) text-white font-medium"
            @click="mobileMenuOpen = false"
          >
            <span>Book Appointment</span>
            <UIcon name="i-lucide-arrow-right" class="size-4" />
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-linear-to-b from-(--brand-soft)/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white border border-slate-200 shadow-xs text-xs font-semibold text-(--brand-ink)">
                <UIcon name="i-lucide-star" class="size-3.5 text-amber-500 fill-amber-500" />
                <span>Rated {{ b?.review_rating || '4.5' }} / 5.0 by {{ b?.review_count || 14 }} patients</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance">
                Professional Dental Care You Can Trust in Karachi
              </h1>
              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Welcome to {{ b?.title || 'Taha Dental Clinic' }}. Providing dependable treatments, teeth whitening, professional polishing, and comprehensive dental solutions in a clean environment.
              </p>
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <a
                  href="#contact"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl bg-(--brand) text-white font-semibold hover:bg-(--brand-dark) transition-all shadow-md text-base"
                >
                  <span>Book Your Visit</span>
                  <UIcon name="i-lucide-arrow-right" class="size-5" />
                </a>
                <a
                  v-if="b?.phone"
                  :href="`tel:${b.phone}`"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl bg-white border border-slate-200 text-slate-700 font-semibold hover:bg-slate-50 transition-all text-base"
                >
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <span>Call {{ b.phone }}</span>
                </a>
              </div>
              <div class="pt-6 grid grid-cols-2 sm:grid-cols-3 gap-4 border-t border-slate-200/60 max-w-xl mx-auto lg:mx-0">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-white border border-slate-100 flex items-center justify-center text-(--brand) shadow-xs">
                    <UIcon name="i-lucide-check-circle" class="size-5" />
                  </div>
                  <div class="text-left">
                    <span class="block text-xs text-slate-500">Environment</span>
                    <span class="block text-sm font-semibold text-slate-800">Clean & Safe</span>
                  </div>
                </div>
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-white border border-slate-100 flex items-center justify-center text-(--brand) shadow-xs">
                    <UIcon name="i-lucide-calendar" class="size-5" />
                  </div>
                  <div class="text-left">
                    <span class="block text-xs text-slate-500">Availability</span>
                    <span class="block text-sm font-semibold text-slate-800">Open Sat & Sun</span>
                  </div>
                </div>
                <div class="col-span-2 sm:col-span-1 flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-white border border-slate-100 flex items-center justify-center text-(--brand) shadow-xs">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div class="text-left">
                    <span class="block text-xs text-slate-500">Location</span>
                    <span class="block text-sm font-semibold text-slate-800">Jacob Lines</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-linear-to-tr from-teal-500/20 to-teal-100/50 rounded-3xl blur-xl -z-10"></div>
                <div class="bg-white p-3 rounded-2xl border border-slate-200 shadow-xl overflow-hidden">
                  <img
                    v-if="b?.thumbnail"
                    :src="b.thumbnail"
                    :alt="b?.title || 'Clinic interior'"
                    class="w-full h-96 sm:h-[420px] object-cover rounded-xl"
                    loading="eager"
                    fetchpriority="high"
                  >
                  <div v-else class="w-full h-96 sm:h-[420px] bg-slate-100 rounded-xl flex items-center justify-center text-slate-400">
                    <UIcon name="i-lucide-image" class="size-16" />
                  </div>
                  <div class="p-4 bg-slate-50 rounded-xl mt-3 flex items-center justify-between">
                    <div>
                      <span class="block text-xs text-slate-500 font-medium">Clinic Status</span>
                      <span class="block text-sm font-bold text-slate-900">Open Today (10 AM - 8 PM)</span>
                    </div>
                    <UBadge color="success" variant="soft" class="font-medium">Verified Care</UBadge>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="py-12 bg-white border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100">
              <span class="block text-3xl sm:text-4xl font-extrabold text-(--brand)">{{ b?.review_rating || '4.5' }}</span>
              <span class="block text-sm font-medium text-slate-600 mt-1">Patient Rating</span>
              <span class="block text-xs text-slate-400 mt-0.5">Based on {{ b?.review_count || 14 }} reviews</span>
            </div>
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100">
              <span class="block text-3xl sm:text-4xl font-extrabold text-(--brand)">7 Days</span>
              <span class="block text-sm font-medium text-slate-600 mt-1">Weekly Schedule</span>
              <span class="block text-xs text-slate-400 mt-0.5">Includes Saturday & Sunday</span>
            </div>
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100">
              <span class="block text-3xl sm:text-4xl font-extrabold text-(--brand)">Expert</span>
              <span class="block text-sm font-medium text-slate-600 mt-1">Experienced Care</span>
              <span class="block text-xs text-slate-400 mt-0.5">Trusted local dentistry</span>
            </div>
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100">
              <span class="block text-3xl sm:text-4xl font-extrabold text-(--brand)">Clean</span>
              <span class="block text-sm font-medium text-slate-600 mt-1">Hygienic Facility</span>
              <span class="block text-xs text-slate-400 mt-0.5">Safe clinical environment</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-lg bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Dedicated Dental Health & Smile Restoration
              </h2>
              <p class="text-slate-600 text-lg leading-relaxed">
                Located conveniently in the Central Jacob Lines area of Karachi, {{ b?.title || 'Taha Dental Clinic' }} offers dependable dental care tailored to your oral health needs. Patients frequently highlight our clean clinic environment, professional treatments, and convenient weekend accessibility.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900">Comprehensive Treatments</h3>
                    <p class="text-sm text-slate-600">From routine polish and whitening to permanent capping and clinical procedures.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900">Convenient Weekend Hours</h3>
                    <p class="text-sm text-slate-600">Open on Saturdays and Sundays to accommodate your busy weekly schedules.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900">Patient Satisfaction Focused</h3>
                    <p class="text-sm text-slate-600">Committed to ensuring you feel comfortable and satisfied throughout your visit.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <img
                    v-if="galleryImages[0]"
                    :src="galleryImages[0]"
                    alt="Clinic view"
                    class="w-full h-64 object-cover rounded-2xl shadow-md"
                    loading="lazy"
                  >
                  <div class="p-6 rounded-2xl bg-(--brand-soft) text-(--brand-ink)">
                    <span class="block text-3xl font-extrabold">14+</span>
                    <span class="block text-sm font-medium mt-1">Verified Google Reviews</span>
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="p-6 rounded-2xl bg-slate-900 text-white">
                    <span class="block text-3xl font-extrabold text-teal-400">7 Days</span>
                    <span class="block text-sm font-medium mt-1 text-slate-300">Open Weekly</span>
                  </div>
                  <img
                    v-if="galleryImages[1] || galleryImages[0]"
                    :src="galleryImages[1] || galleryImages[0]"
                    alt="Dental care"
                    class="w-full h-64 object-cover rounded-2xl shadow-md"
                    loading="lazy"
                  >
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-lg bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Our Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Professional Dental Treatments & Care
            </h2>
            <p class="text-slate-600 text-lg">
              Explore our core dental services designed to keep your smile healthy and radiant.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div
              v-for="(service, index) in servicesList"
              :key="index"
              class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs hover:shadow-md transition-all flex flex-col justify-between group"
            >
              <div>
                <div class="size-14 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6 transition-transform group-hover:scale-110">
                  <UIcon :name="service.icon" class="size-7" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
                <p class="text-slate-600 text-sm leading-relaxed">{{ service.description }}</p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-(--brand)">Available In-Clinic</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 text-slate-400 group-hover:text-(--brand) group-hover:translate-x-1 transition-all" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length > 0" id="gallery" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-lg bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Clinic Gallery
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              A Glimpse Inside Our Clinic
            </h2>
            <p class="text-slate-600 text-lg">
              Photos of our clean environment, treatment spaces, and patient experiences.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(img, idx) in galleryImages"
              :key="idx"
              class="group relative overflow-hidden rounded-2xl bg-slate-100 aspect-4/3 border border-slate-200"
            >
              <img
                :src="img"
                :alt="`Clinic photo ${idx + 1}`"
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
                loading="lazy"
              >
              <div class="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-6">
                <span class="text-white text-sm font-medium">Taha Dental Clinic Karachi</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-lg bg-teal-950 text-teal-300 text-xs font-semibold tracking-wide uppercase">
                Why Patients Choose Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
                Trusted Dental Care in Central Jacob Lines
              </h2>
              <p class="text-slate-300 text-lg leading-relaxed">
                Patients appreciate our consistent quality, weekend availability, and straightforward approach to dental treatments.
              </p>
              <div class="pt-4">
                <a
                  href="#contact"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-(--brand) text-white font-semibold hover:bg-(--brand-dark) transition-all text-sm shadow-md"
                >
                  <span>Book Your Appointment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-slate-800/80 p-8 rounded-2xl border border-slate-700">
                <div class="size-12 rounded-xl bg-teal-950 text-teal-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-shield-check" class="size-6" />
                </div>
                <h3 class="text-xl font-bold mb-2">Clean & Hygienic</h3>
                <p class="text-slate-400 text-sm">Reviewers frequently highlight our clean clinic environment and orderly setup.</p>
              </div>
              <div class="bg-slate-800/80 p-8 rounded-2xl border border-slate-700">
                <div class="size-12 rounded-xl bg-teal-950 text-teal-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-calendar-days" class="size-6" />
                </div>
                <h3 class="text-xl font-bold mb-2">Open Weekends</h3>
                <p class="text-slate-400 text-sm">Conveniently open on Saturdays and Sundays to fit your personal schedule.</p>
              </div>
              <div class="bg-slate-800/80 p-8 rounded-2xl border border-slate-700">
                <div class="size-12 rounded-xl bg-teal-950 text-teal-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-user-check" class="size-6" />
                </div>
                <h3 class="text-xl font-bold mb-2">Experienced Doctor</h3>
                <p class="text-slate-400 text-sm">Patients note the experienced care and sincere dedication provided during visits.</p>
              </div>
              <div class="bg-slate-800/80 p-8 rounded-2xl border border-slate-700">
                <div class="size-12 rounded-xl bg-teal-950 text-teal-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-map-pin" class="size-6" />
                </div>
                <h3 class="text-xl font-bold mb-2">Accessible Location</h3>
                <p class="text-slate-400 text-sm">Situated centrally in Jacob Lines, Karachi, making it easy to reach.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand-soft) border-y border-teal-100">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
            Ready to Take Care of Your Dental Health?
          </h2>
          <p class="text-slate-600 text-lg max-w-2xl mx-auto">
            Contact us today to schedule your checkup, teeth whitening, or dental treatment at Taha Dental Clinic.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4">
            <a
              href="#contact"
              class="inline-flex items-center gap-2 px-8 py-4 rounded-xl bg-(--brand) text-white font-semibold hover:bg-(--brand-dark) transition-all shadow-md"
            >
              <span>Send an Enquiry</span>
              <UIcon name="i-lucide-arrow-right" class="size-5" />
            </a>
            <a
              v-if="b?.phone"
              :href="`tel:${b.phone}`"
              class="inline-flex items-center gap-2 px-8 py-4 rounded-xl bg-white border border-slate-200 text-slate-700 font-semibold hover:bg-slate-50 transition-all shadow-xs"
            >
              <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
              <span>{{ b.phone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-lg bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Patient Reviews
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Selected Reviews & Feedback
            </h2>
            <p class="text-slate-600 text-lg">
              Read authentic feedback from patients who have visited our clinic.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="(review, index) in reviewsList"
              :key="index"
              class="bg-slate-50 p-8 rounded-2xl border border-slate-200/80 shadow-xs flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center justify-between mb-4">
                  <div class="flex items-center gap-1">
                    <UIcon
                      v-for="star in 5"
                      :key="star"
                      name="i-lucide-star"
                      class="size-4"
                      :class="star <= (review.Rating || 5) ? 'text-amber-500 fill-amber-500' : 'text-slate-300'"
                    />
                  </div>
                  <span class="text-xs font-medium text-slate-400">Google Review</span>
                </div>
                <p class="text-slate-700 text-sm leading-relaxed mb-6 italic">
                  "{{ review.Description }}"
                </p>
              </div>
              <div class="flex items-center justify-between pt-4 border-t border-slate-200/60">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-teal-100 text-(--brand-ink) font-bold flex items-center justify-center text-sm">
                    {{ review.Name ? review.Name.charAt(0) : 'P' }}
                  </div>
                  <div>
                    <span class="block font-semibold text-sm text-slate-900">{{ review.Name || 'Patient' }}</span>
                    <span class="block text-xs text-slate-500">{{ review.When || 'Verified visitor' }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-slate-50 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-lg bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Schedule & Hours
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-slate-600 text-lg">
              We are open 7 days a week to serve you with convenient timings.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden p-6 sm:p-8">
            <div class="space-y-4">
              <div
                v-for="(hoursArray, day) in b?.open_hours || {}"
                :key="day"
                class="flex items-center justify-between py-3 border-b border-slate-100 last:border-0"
                :class="{'font-bold text-(--brand)': day === todayDayName}"
              >
                <div class="flex items-center gap-3">
                  <div class="size-2 rounded-full" :class="day === todayDayName ? 'bg-(--brand)' : 'bg-slate-300'"></div>
                  <span class="text-slate-800 text-base">{{ day }}</span>
                  <UBadge v-if="day === todayDayName" size="xs" variant="soft" color="success">Today</UBadge>
                </div>
                <span class="text-slate-600 font-medium">
                  {{ Array.isArray(hoursArray) ? hoursArray.join(', ') : hoursArray }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-lg bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Our Location
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Visit Our Clinic in Karachi
            </h2>
            <p class="text-slate-600 text-lg">
              {{ b?.address || 'Central Jacob Lines Karachi, 74400, Pakistan' }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-slate-50 p-8 rounded-2xl border border-slate-200">
              <h3 class="text-xl font-bold text-slate-900">Clinic Information</h3>
              <div class="space-y-4">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-white border border-slate-200 flex items-center justify-center text-(--brand) shrink-0 shadow-xs">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-400 uppercase">Address</span>
                    <span class="text-slate-800 font-medium">{{ b?.address || 'Central Jacob Lines Karachi, 74400, Pakistan' }}</span>
                  </div>
                </div>
                <div v-if="b?.phone" class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-white border border-slate-200 flex items-center justify-center text-(--brand) shrink-0 shadow-xs">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-400 uppercase">Phone</span>
                    <a :href="`tel:${b.phone}`" class="text-slate-800 font-medium hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-white border border-slate-200 flex items-center justify-center text-(--brand) shrink-0 shadow-xs">
                    <UIcon name="i-lucide-compass" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-400 uppercase">Plus Code</span>
                    <span class="text-slate-800 font-medium">{{ b?.plus_code || 'V29Q+C3 Karachi' }}</span>
                  </div>
                </div>
              </div>
              <div class="pt-4">
                <a
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || 'Taha Dental Clinic Karachi')}`"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold hover:bg-(--brand-dark) transition-all shadow-sm text-sm"
                >
                  <span>Open in Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 h-[400px] sm:h-[450px] rounded-2xl overflow-hidden border border-slate-200 shadow-sm">
              <iframe
                title="Taha Dental Clinic Map"
                src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3619.4320015509787!2d67.037724!3d24.8686243!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3eb33e66891e91ef%3A0x84a7ba72a8cc6c40!2sTaha%20Dental%20Clinic!5e0!3m2!1sen!2s!4v1700000000000!5m2!1sen!2s"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-slate-50 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-lg bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              FAQ
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-lg">
              Find answers to common questions about our dental clinic and services.
            </p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(faq, idx) in faqs"
              :key="idx"
              class="group bg-white p-6 rounded-2xl border border-slate-200 shadow-xs open:ring-2 open:ring-teal-600 transition-all"
            >
              <summary class="flex items-center justify-between font-semibold text-slate-900 cursor-pointer list-none text-lg">
                <span>{{ faq.question }}</span>
                <span class="transition-transform group-open:rotate-180 text-slate-400">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed border-t border-slate-100 pt-4">
                {{ faq.answer }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-lg bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Get in Touch
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Contact & Appointments
            </h2>
            <p class="text-slate-600 text-lg">
              Send us an enquiry or reach out directly via phone.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-8 bg-slate-50 p-8 sm:p-10 rounded-2xl border border-slate-200">
              <h3 class="text-2xl font-bold text-slate-900">Direct Contact</h3>
              <p class="text-slate-600 text-sm">
                Have questions about our treatments or want to book an appointment? Get in touch with us today.
              </p>

              <div class="space-y-6">
                <div v-if="b?.phone" class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-white border border-slate-200 flex items-center justify-center text-(--brand) shrink-0 shadow-xs">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-400 uppercase">Phone Number</span>
                    <a :href="`tel:${b.phone}`" class="text-slate-900 font-semibold text-lg hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-white border border-slate-200 flex items-center justify-center text-(--brand) shrink-0 shadow-xs">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-400 uppercase">Location</span>
                    <span class="text-slate-800 font-medium">{{ b?.address || 'Central Jacob Lines Karachi, 74400, Pakistan' }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-white border border-slate-200 flex items-center justify-center text-(--brand) shrink-0 shadow-xs">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold text-slate-400 uppercase">Working Hours</span>
                    <span class="text-slate-800 font-medium">Mon–Sat: 10 AM – 8 PM<br>Sun: 10 AM – 2 PM</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-2xl border border-slate-200 shadow-sm">
              <h3 class="text-2xl font-bold text-slate-900 mb-6">Send an Enquiry</h3>
              <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-field">Website</label>
                  <input
                    id="website-field"
                    v-model="contactForm.website"
                    type="text"
                    tabindex="-1"
                    autocomplete="off"
                  >
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="contact-name" class="block text-sm font-semibold text-slate-800">
                      Your Name <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="contact-name"
                      v-model="contactForm.name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Enter your name"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 outline-hidden transition-all text-sm"
                    >
                  </div>
                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-semibold text-slate-800">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="contact-email"
                      v-model="contactForm.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="Enter your email"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 outline-hidden transition-all text-sm"
                    >
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="contact-phone" class="block text-sm font-semibold text-slate-800">
                    Phone Number (Optional)
                  </label>
                  <input
                    id="contact-phone"
                    v-model="contactForm.phone"
                    type="tel"
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="Enter your phone number"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 outline-hidden transition-all text-sm"
                  >
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-semibold text-slate-800">
                    Message <span class="text-red-500">*</span>
                  </label>
                  <textarea
                    id="contact-message"
                    v-model="contactForm.message"
                    rows="4"
                    required
                    maxlength="2000"
                    placeholder="Describe your inquiry or appointment request..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 outline-hidden transition-all text-sm"
                  ></textarea>
                </div>

                <div>
                  <button
                    type="submit"
                    class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl bg-(--brand) text-white font-semibold hover:bg-(--brand-dark) transition-all shadow-md text-base min-h-[44px]"
                  >
                    <span>Send Message via Email App</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>
                  <p class="text-xs text-slate-500 mt-3">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formMessage" aria-live="polite" class="p-4 rounded-xl text-sm" :class="formStatus === 'error' ? 'bg-red-50 text-red-800 border border-red-200' : 'bg-teal-50 text-teal-900 border border-teal-200'">
                  {{ formMessage }}
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          <div class="space-y-4">
            <span class="text-white font-bold text-lg block">{{ b?.title || 'Taha Dental Clinic' }}</span>
            <p class="text-sm text-slate-400 leading-relaxed">
              Professional dental care, teeth whitening, polishing, and restorative treatments in Central Jacob Lines, Karachi.
            </p>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider mb-4">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider mb-4">Working Hours</h4>
            <ul class="space-y-2 text-sm">
              <li>Mon – Sat: 10:00 AM – 8:00 PM</li>
              <li>Sunday: 10:00 AM – 2:00 PM</li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm uppercase tracking-wider mb-4">Contact</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="b?.phone"><a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a></li>
              <li>{{ b?.address || 'Central Jacob Lines Karachi' }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Taha Dental Clinic' }}. All rights reserved.</p>
          <p>Professional dental clinic in Karachi, Pakistan.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center justify-between gap-3 shadow-lg">
      <a
        v-if="b?.phone"
        :href="`tel:${b.phone}`"
        class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-slate-100 text-slate-800 font-semibold text-sm min-h-[44px]"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a
        href="#contact"
        class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm min-h-[44px] shadow-sm"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
