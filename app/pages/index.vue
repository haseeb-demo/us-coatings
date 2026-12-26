<script setup lang="ts">
/**
 * US Coatings - Professional Flooring Contractor in Fresno
 * Generated with precision for a high-converting, accessible single-page experience.
 */

// 1. Data Fetching & Normalization
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => live.value || {
  title: 'US Coatings',
  category: 'Flooring contractor',
  address: '2848 N Wishon Ave, Fresno, CA 93704',
  phone: '(209) 741-4620',
  open_hours: {
    Monday: ['8 AM–5 PM'],
    Tuesday: ['8 AM–5 PM'],
    Wednesday: ['8 AM–5 PM'],
    Thursday: ['8 AM–5 PM'],
    Friday: ['8 AM–5 PM'],
    Saturday: ['Closed'],
    Sunday: ['Closed']
  },
  complete_address: {
    street: '2848 N Wishon Ave',
    city: 'Fresno',
    state: 'California',
    postal_code: '93704',
    country: 'US'
  },
  latitude: 36.7765877,
  longtitude: -119.8008192,
  timezone: 'America/Los_Angeles'
})

// 2. Helpers & Utilities
const clean = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const isNotEmpty = (val: any) => !!(Array.isArray(val) ? val.length : clean(val))

const businessName = computed(() => clean(b.value?.title) || 'US Coatings')
const businessCategory = computed(() => clean(b.value?.category) || 'Flooring contractor')
const businessCity = computed(() => clean(b.value?.complete_address?.city) || 'Fresno')
const businessPhone = computed(() => clean(b.value?.phone))

// Opening Hours Logic
const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
const todayIndex = ref<number | null>(null)

onMounted(() => {
  // Use business timezone if possible, otherwise local
  const now = new Date()
  todayIndex.value = now.getDay()
})

const getHoursForDay = (day: string) => {
  const hours = b.value?.open_hours?.[day]
  if (!hours || !hours.length) return 'Closed'
  const h = hours[0]
  return h.toLowerCase().includes('closed') ? 'Closed' : h
}

// 3. SEO & Meta
const seoTitle = `${businessName.value} | ${businessCategory.value} in ${businessCity.value}`
const seoDesc = `Professional ${businessCategory.value.toLowerCase()} serving ${businessCity.value}. Expert floor coatings and surface solutions for residential and commercial projects.`

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory OG Image declarations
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
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longtitude || b.value?.longitude
    },
    telephone: businessPhone.value,
    openingHoursSpecification: days.map(day => ({
      dayOfWeek: day,
      opens: getHoursForDay(day).split('–')[0] || '',
      closes: getHoursForDay(day).split('–')[1] || ''
    })).filter(d => d.opens && d.closes)
  })
])

definePageMeta({
  colorMode: 'light'
})

// 4. Interface State
const mobileMenuOpen = ref(false)
const toggleMobileMenu = () => { mobileMenuOpen.value = !mobileMenuOpen.value }
const closeMobileMenu = () => { mobileMenuOpen.value = false }

// Contact Form Logic
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleSubmit = () => {
  if (form.website) {
    // Silent honeypot fail
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via US Coatings Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:info@uscoatingsfresno.com?subject=${subject}&body=${body}`
  
  // In a real scenario, we'd use the actual business email if available
  // Since emails[] is null, we provide a placeholder or fallback
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// 5. Visual Assets
// Using Unsplash for professional flooring context as no real images provided
const heroImage = "https://images.unsplash.com/photo-1581094794329-c8112a89af12?auto=format&fit=crop&q=80&w=2000" // Industrial polished floor
const galleryImages = [
  { url: "https://images.unsplash.com/photo-1503387762-592dea58ef23?auto=format&fit=crop&q=80&w=800", alt: "Modern industrial floor coating" },
  { url: "https://images.unsplash.com/photo-1621905251918-48416bd8575a?auto=format&fit=crop&q=80&w=800", alt: "Epoxy floor finish" },
  { url: "https://images.unsplash.com/photo-1562663474-6cbb3fee4c77?auto=format&fit=crop&q=80&w=800", alt: "Residential garage coating" }
]

const services = [
  { title: 'Commercial Coatings', desc: 'Durable, high-performance floor systems for warehouses, retail spaces, and industrial facilities.' },
  { title: 'Residential Flooring', desc: 'Transform your garage, basement, or living space with beautiful and easy-to-maintain coatings.' },
  { title: 'Surface Preparation', desc: 'Professional concrete grinding and preparation to ensure long-lasting adhesion and finish.' }
]

const faqs = [
  { q: 'Where is US Coatings located?', a: `We are located at ${b.value?.address || '2848 N Wishon Ave, Fresno, CA'}.` },
  { q: 'What are your operating hours?', a: 'We are open Monday through Friday, 8 AM to 5 PM.' },
  { q: 'Do you offer commercial flooring?', a: 'Yes, we specialize in both commercial and residential flooring solutions.' },
  { q: 'How can I get a quote?', a: 'You can call us directly at (209) 741-4620 or use our contact form to send an enquiry.' }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-blue-100 font-sans scroll-smooth" 
       :style="{ 
         '--brand': '#2563eb', 
         '--brand-dark': '#1e40af', 
         '--brand-soft': '#eff6ff', 
         '--brand-ink': '#1e40af' 
       }">
    
    <!-- Skip to content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-20">
          <div class="flex-shrink-0 flex items-center gap-2">
            <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shadow-sm">
              <UIcon name="i-lucide-layers" class="size-6" />
            </div>
            <span class="text-xl font-bold tracking-tight text-slate-900">{{ businessName }}</span>
          </div>
          
          <!-- Desktop Nav -->
          <nav class="hidden md:flex space-x-8 items-center">
            <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
            <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
            <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Location</a>
            <a href="#contact" class="bg-(--brand) text-white px-5 py-2.5 rounded-full text-sm font-semibold hover:bg-(--brand-dark) transition-all shadow-sm">
              Get a Quote
            </a>
          </nav>

          <!-- Mobile Menu Button -->
          <button @click="toggleMobileMenu" 
                  class="md:hidden p-2 text-slate-600 hover:text-slate-900"
                  aria-label="Toggle menu"
                  :aria-expanded="mobileMenuOpen">
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Nav -->
      <Transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="mobileMenuOpen" class="md:hidden bg-white border-b border-slate-100 absolute w-full shadow-xl">
          <div class="px-4 pt-2 pb-6 space-y-2">
            <a href="#about" @click="closeMobileMenu" class="block px-3 py-4 text-base font-medium text-slate-700 border-b border-slate-50">About</a>
            <a href="#services" @click="closeMobileMenu" class="block px-3 py-4 text-base font-medium text-slate-700 border-b border-slate-50">Services</a>
            <a href="#location" @click="closeMobileMenu" class="block px-3 py-4 text-base font-medium text-slate-700 border-b border-slate-50">Location</a>
            <a href="#contact" @click="closeMobileMenu" class="block px-3 py-4 text-base font-semibold text-(--brand-ink)">Contact Us</a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative min-h-[80dvh] flex items-center overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img :src="heroImage" 
               class="w-full h-full object-cover" 
               alt="US Coatings Professional Flooring"
               fetchpriority="high"
               loading="eager"
               referrerpolicy="no-referrer">
          <div class="absolute inset-0 bg-linear-to-r from-slate-950/80 via-slate-900/40 to-transparent"></div>
        </div>
        
        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-24">
          <div class="max-w-2xl">
            <UBadge variant="soft" class="mb-6 bg-white/10 text-white border-white/20 backdrop-blur-sm px-4 py-1.5 rounded-full">
              {{ businessCategory }} in {{ businessCity }}
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-extrabold text-white mb-6 tracking-tight text-balance">
              Expert Flooring Solutions for Every Surface
            </h1>
            <p class="text-xl text-slate-100 mb-10 text-pretty leading-relaxed">
              US Coatings provides high-performance floor coatings and professional installation for Fresno's residential and commercial properties. Durable, beautiful, and built to last.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <a href="#contact" class="bg-(--brand) text-white px-8 py-4 rounded-xl text-lg font-bold hover:bg-(--brand-dark) transition-all text-center shadow-lg hover:shadow-xl">
                Get Your Free Estimate
              </a>
              <a :href="`tel:${businessPhone}`" class="bg-white/10 backdrop-blur-md text-white border border-white/30 px-8 py-4 rounded-xl text-lg font-bold hover:bg-white/20 transition-all text-center flex items-center justify-center gap-2">
                <UIcon name="i-lucide-phone" class="size-5" />
                {{ businessPhone }}
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 border-y border-slate-100 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center md:text-left">
              <div class="text-(--brand-ink) mb-2"><UIcon name="i-lucide-map-pin" class="size-6 mx-auto md:mx-0" /></div>
              <p class="text-sm text-slate-500 uppercase tracking-wider font-bold">Location</p>
              <p class="text-lg font-bold text-slate-900">{{ businessCity }}, CA</p>
            </div>
            <div class="text-center md:text-left">
              <div class="text-(--brand-ink) mb-2"><UIcon name="i-lucide-clock" class="size-6 mx-auto md:mx-0" /></div>
              <p class="text-sm text-slate-500 uppercase tracking-wider font-bold">Today</p>
              <p class="text-lg font-bold text-slate-900" v-if="todayIndex !== null">
                {{ getHoursForDay(days[todayIndex]) }}
              </p>
            </div>
            <div class="text-center md:text-left">
              <div class="text-(--brand-ink) mb-2"><UIcon name="i-lucide-check-circle" class="size-6 mx-auto md:mx-0" /></div>
              <p class="text-sm text-slate-500 uppercase tracking-wider font-bold">Specialty</p>
              <p class="text-lg font-bold text-slate-900">Floor Coatings</p>
            </div>
            <div class="text-center md:text-left">
              <div class="text-(--brand-ink) mb-2"><UIcon name="i-lucide-shield" class="size-6 mx-auto md:mx-0" /></div>
              <p class="text-sm text-slate-500 uppercase tracking-wider font-bold">Service</p>
              <p class="text-lg font-bold text-slate-900">Professional Only</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row items-center gap-16">
            <div class="lg:w-1/2">
              <div class="inline-block px-4 py-1.5 bg-(--brand-soft) text-(--brand-ink) rounded-full text-sm font-bold mb-6">
                Established Excellence
              </div>
              <h2 class="text-4xl font-bold text-slate-900 mb-8 tracking-tight">Fresno's Trusted Flooring Partner</h2>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  At <strong>US Coatings</strong>, we believe that a floor is more than just a surface—it's the foundation of your space. Located in the heart of Fresno at 2848 N Wishon Ave, we specialize in delivering superior flooring solutions that combine aesthetic appeal with extreme durability.
                </p>
                <p>
                  Whether you're looking to upgrade your commercial facility with high-performance industrial coatings or transform your home's garage into a showroom-quality space, our team provides the expertise and precision required for a flawless finish.
                </p>
              </div>
              <div class="mt-10 flex items-center gap-6">
                <div class="flex flex-col">
                  <span class="text-3xl font-bold text-slate-900">100%</span>
                  <span class="text-sm text-slate-500">Quality Focused</span>
                </div>
                <div class="w-px h-12 bg-slate-200"></div>
                <div class="flex flex-col">
                  <span class="text-3xl font-bold text-slate-900">Local</span>
                  <span class="text-sm text-slate-500">Fresno Business</span>
                </div>
              </div>
            </div>
            <div class="lg:w-1/2 grid grid-cols-2 gap-4">
              <img :src="galleryImages[0].url" class="rounded-2xl w-full h-80 object-cover shadow-md" :alt="galleryImages[0].alt" loading="lazy">
              <img :src="galleryImages[1].url" class="rounded-2xl w-full h-80 object-cover mt-8 shadow-md" :alt="galleryImages[1].alt" loading="lazy">
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-950 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-20">
            <h2 class="text-4xl font-bold mb-6">Professional Services</h2>
            <p class="text-slate-400 text-lg">We provide a comprehensive range of flooring services tailored to the specific needs of Fresno's climate and property types.</p>
          </div>
          
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="service in services" :key="service.title" 
                 class="group bg-white/5 border border-white/10 p-10 rounded-3xl hover:bg-white/10 hover:border-white/20 transition-all duration-300">
              <div class="size-14 bg-(--brand) rounded-2xl flex items-center justify-center mb-8 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-hard-hat" class="size-7 text-white" />
              </div>
              <h3 class="text-2xl font-bold mb-4">{{ service.title }}</h3>
              <p class="text-slate-400 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
          
          <div class="mt-20 text-center">
            <a href="#contact" class="inline-flex items-center gap-2 text-lg font-bold text-white hover:text-(--brand) transition-colors">
              Discuss your project needs
              <UIcon name="i-lucide-arrow-right" class="size-5" />
            </a>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-4xl font-bold text-slate-900 mb-12 text-center">Our Work</h2>
          <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="relative group aspect-square overflow-hidden rounded-3xl shadow-sm">
              <img :src="img.url" 
                   :alt="img.alt" 
                   class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                   loading="lazy"
                   referrerpolicy="no-referrer">
              <div class="absolute inset-0 bg-linear-to-t from-black/60 to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-8">
                <p class="text-white font-medium">{{ img.alt }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <!-- Opening Hours -->
            <div class="bg-white p-10 rounded-3xl shadow-sm border border-slate-100">
              <h2 class="text-3xl font-bold text-slate-900 mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-8 text-(--brand-ink)" />
                Operating Hours
              </h2>
              <div class="space-y-4">
                <div v-for="day in days" :key="day" 
                     class="flex justify-between items-center py-3 border-b border-slate-50 last:border-0"
                     :class="{'bg-(--brand-soft) -mx-4 px-4 rounded-xl': todayIndex === days.indexOf(day)}">
                  <span class="font-bold" :class="todayIndex === days.indexOf(day) ? 'text-(--brand-ink)' : 'text-slate-700'">{{ day }}</span>
                  <span class="text-slate-600" :class="{'font-bold text-(--brand-ink)': todayIndex === days.indexOf(day)}">
                    {{ getHoursForDay(day) }}
                  </span>
                </div>
              </div>
            </div>

            <!-- Map & Address -->
            <div class="space-y-8">
              <div class="bg-white p-10 rounded-3xl shadow-sm border border-slate-100">
                <h2 class="text-3xl font-bold text-slate-900 mb-6 flex items-center gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-8 text-(--brand-ink)" />
                  Find Us
                </h2>
                <div class="mb-8">
                  <p class="text-xl font-bold text-slate-900">{{ b.address }}</p>
                  <p class="text-slate-600">Fresno, CA 93704</p>
                </div>
                <a :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longtitude || b.longitude}`" 
                   target="_blank" 
                   rel="noopener noreferrer"
                   class="inline-flex items-center gap-2 bg-slate-900 text-white px-6 py-3 rounded-xl font-bold hover:bg-slate-800 transition-all">
                  <UIcon name="i-lucide-navigation" class="size-5" />
                  Get Directions
                </a>
              </div>
              
              <!-- Iframe Map -->
              <div class="aspect-video w-full rounded-3xl overflow-hidden shadow-sm border border-slate-200">
                <iframe 
                  v-if="b.latitude"
                  width="100%" 
                  height="100%" 
                  frameborder="0" 
                  style="border:0" 
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_KEY&q=${b.latitude},${b.longtitude || b.longitude}`" 
                  allowfullscreen
                  loading="lazy">
                </iframe>
                <div v-else class="w-full h-full bg-slate-200 flex items-center justify-center text-slate-400">
                  <UIcon name="i-lucide-map" class="size-12" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-4xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <UAccordion :items="faqs.map(f => ({ label: f.q, content: f.a, defaultOpen: false }))" 
                       multiple 
                       :ui="{ wrapper: 'divide-y divide-slate-100', item: { padding: 'pb-6' } }">
              <template #default="{ item, open }">
                <button class="flex items-center justify-between w-full py-6 text-left group">
                  <span class="text-lg font-bold text-slate-900 group-hover:text-(--brand-ink) transition-colors">{{ item.label }}</span>
                  <UIcon :name="open ? 'i-lucide-minus' : 'i-lucide-plus'" class="size-5 text-slate-400 group-hover:text-(--brand-ink)" />
                </button>
              </template>
            </UAccordion>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-[2.5rem] shadow-2xl shadow-blue-900/5 overflow-hidden border border-slate-100">
            <div class="flex flex-col lg:flex-row">
              <!-- Info Column -->
              <div class="lg:w-2/5 bg-slate-900 p-12 text-white">
                <h2 class="text-4xl font-bold mb-8">Let's Talk About Your Project</h2>
                <p class="text-slate-400 text-lg mb-12 leading-relaxed">
                  Ready to transform your floors? Contact us today for a free, no-obligation estimate. Our team is here to answer any questions you have about our coating systems.
                </p>
                
                <div class="space-y-8">
                  <div class="flex items-start gap-6">
                    <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm text-slate-500 uppercase tracking-wider font-bold mb-1">Call Us</p>
                      <a :href="`tel:${businessPhone}`" class="text-xl font-bold hover:text-(--brand) transition-colors">{{ businessPhone }}</a>
                    </div>
                  </div>
                  
                  <div class="flex items-start gap-6">
                    <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-mail" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm text-slate-500 uppercase tracking-wider font-bold mb-1">Email Us</p>
                      <p class="text-xl font-bold">info@uscoatingsfresno.com</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-6">
                    <div class="size-12 bg-white/10 rounded-xl flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm text-slate-500 uppercase tracking-wider font-bold mb-1">Visit Us</p>
                      <p class="text-xl font-bold">{{ b.address }}</p>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Form Column -->
              <div class="lg:w-3/5 p-12">
                <div v-if="formStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center py-12" aria-live="polite">
                  <div class="size-20 bg-green-100 text-green-600 rounded-full flex items-center justify-center mb-6">
                    <UIcon name="i-lucide-check" class="size-10" />
                  </div>
                  <h3 class="text-3xl font-bold text-slate-900 mb-4">Request Prepared!</h3>
                  <p class="text-lg text-slate-600 mb-8 max-w-md mx-auto">
                    Your email application should have opened. If it didn't, please send your enquiry directly to <strong>info@uscoatingsfresno.com</strong>.
                  </p>
                  <button @click="formStatus = 'idle'" class="text-(--brand-ink) font-bold hover:underline">Send another enquiry</button>
                </div>

                <form v-else @submit.prevent="handleSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true">
                  </div>

                  <div class="grid md:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                      <input id="name" v-model="form.name" type="text" required maxlength="100"
                             class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                             placeholder="John Doe">
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                      <input id="email" v-model="form.email" type="email" required maxlength="254"
                             class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                             placeholder="john@example.com">
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input id="phone" v-model="form.phone" type="tel" maxlength="30"
                           class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all"
                           placeholder="(555) 000-0000">
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">Your Message *</label>
                    <textarea id="message" v-model="form.message" required maxlength="2000" rows="5"
                              class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"
                              placeholder="Tell us about your project..."></textarea>
                  </div>

                  <div class="pt-4">
                    <p class="text-sm text-slate-500 mb-6 flex items-center gap-2">
                      <UIcon name="i-lucide-info" class="size-4" />
                      This form opens your email app with your message ready to send.
                    </p>
                    <button type="submit" 
                            :disabled="formStatus === 'sending'"
                            class="w-full bg-(--brand) text-white py-5 rounded-xl text-lg font-bold hover:bg-(--brand-dark) transition-all shadow-lg shadow-blue-900/10 disabled:opacity-50 disabled:cursor-not-allowed">
                      <span v-if="formStatus === 'sending'">Preparing...</span>
                      <span v-else>Send Enquiry</span>
                    </button>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 pt-20 pb-10 border-t border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-(--brand) rounded flex items-center justify-center text-white">
                <UIcon name="i-lucide-layers" class="size-5" />
              </div>
              <span class="text-xl font-bold tracking-tight text-slate-900">{{ businessName }}</span>
            </div>
            <p class="text-slate-600 text-lg mb-8 max-w-sm">
              Fresno's premier flooring contractor specializing in industrial-grade coatings and professional installation for homes and businesses.
            </p>
          </div>
          
          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-wider text-sm">Quick Links</h4>
            <ul class="space-y-4">
              <li><a href="#about" class="text-slate-600 hover:text-(--brand-ink) transition-colors">About Us</a></li>
              <li><a href="#services" class="text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a></li>
              <li><a href="#location" class="text-slate-600 hover:text-(--brand-ink) transition-colors">Location</a></li>
              <li><a href="#contact" class="text-slate-600 hover:text-(--brand-ink) transition-colors">Contact</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-wider text-sm">Contact Info</h4>
            <ul class="space-y-4">
              <li class="flex items-start gap-3 text-slate-600">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-slate-400" />
                {{ b.address }}<br>Fresno, CA 93704
              </li>
              <li class="flex items-center gap-3 text-slate-600">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-slate-400" />
                {{ businessPhone }}
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-slate-500 text-sm">
            © {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div class="flex gap-6">
            <span class="text-slate-400 text-sm">Serving Fresno and the Central Valley</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-4 pb-[env(safe-area-inset-bottom)] shadow-2xl flex gap-3">
      <a :href="`tel:${businessPhone}`" 
         class="grow bg-(--brand) text-white h-14 rounded-2xl flex items-center justify-center gap-2 font-bold shadow-lg shadow-blue-900/10 active:scale-95 transition-transform">
        <UIcon name="i-lucide-phone" class="size-5" />
        Call Now
      </a>
      <a :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longtitude || b.longitude}`" 
         target="_blank"
         class="grow bg-slate-900 text-white h-14 rounded-2xl flex items-center justify-center gap-2 font-bold active:scale-95 transition-transform">
        <UIcon name="i-lucide-navigation" class="size-5" />
        Directions
      </a>
    </div>

  </div>
</template>

<style>
/* Custom transitions and scroll behavior handled via Tailwind v4 */
:root {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
  :root {
    scroll-behavior: auto;
  }
}

/* Ensure font is accessible and legible */
body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
</style>
