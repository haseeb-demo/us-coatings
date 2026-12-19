<script setup lang="ts">
/**
 * US Coatings - Professional Flooring Solutions
 * Generated Nuxt 4 Landing Page
 */

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Defensive Data Normalization
const b = computed(() => {
  const data = live.value || {
    title: 'US Coatings',
    category: 'Flooring contractor',
    phone: '(209) 741-4620',
    address: '2848 N Wishon Ave, Fresno, CA 93704',
    complete_address: {
      street: '2848 N Wishon Ave',
      city: 'Fresno',
      state: 'California',
      postal_code: '93704',
      country: 'US'
    },
    open_hours: {
      Monday: ['8 AM–5 PM'],
      Tuesday: ['8 AM–5 PM'],
      Wednesday: ['8 AM–5 PM'],
      Thursday: ['8 AM–5 PM'],
      Friday: ['8 AM–5 PM'],
      Saturday: ['Closed'],
      Sunday: ['Closed']
    },
    timezone: 'America/Los_Angeles'
  }
  return data
})

// 3. SEO & Metadata
const title = computed(() => `${b.value?.title || 'US Coatings'} | ${b.value?.category || 'Flooring Contractor'} in Fresno, CA`)
const description = computed(() => `Professional flooring solutions by ${b.value?.title || 'US Coatings'} in Fresno. Specialized in durable coatings for residential and commercial properties. Call ${b.value?.phone || ''} for enquiries.`)

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

definePageMeta({
  colorMode: 'light'
})

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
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

// Schema.org
useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title || 'US Coatings',
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'US'
    },
    telephone: b.value?.phone || '',
    image: b.value?.thumbnail || 'https://images.unsplash.com/photo-1581094794329-c8112a89af12?auto=format&fit=crop&q=80&w=1200',
    geo: {
      latitude: b.value?.latitude || 36.7765877,
      longitude: b.value?.longtitude || b.value?.longitude || -119.8008192
    }
  })
])

// 4. UI State
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// 5. Contact Form Logic
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (status.value === 'sending') return
  
  // Honeypot check
  if (form.website) {
    status.value = 'success'
    return
  }

  // Basic validation
  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) {
    return
  }

  status.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'info@uscoatings.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    status.value = 'success'
  }, 500)
}

// 6. Helpers
const cleanPhone = (p: string) => p?.replace(/\D/g, '')
const mapsUrl = computed(() => {
  const addr = b.value?.address || '2848 N Wishon Ave, Fresno, CA 93704'
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addr)}`
})

const services = [
  { title: 'Floor Coatings', desc: 'Durable, high-performance coatings for concrete and industrial surfaces.', icon: 'i-lucide-layers' },
  { title: 'Commercial Solutions', desc: 'Heavy-duty flooring designed for high-traffic commercial environments.', icon: 'i-lucide-briefcase' },
  { title: 'Residential Upgrades', desc: 'Transform your garage or home interior with premium aesthetic finishes.', icon: 'i-lucide-home' },
  { title: 'Surface Preparation', desc: 'Expert concrete grinding and leveling to ensure a flawless finish.', icon: 'i-lucide-hammer' }
]

const faqs = [
  { q: 'What areas do you serve?', a: 'We primarily serve Fresno, California and the surrounding regions.' },
  { q: 'What types of flooring do you specialize in?', a: 'As a dedicated flooring contractor, we focus on high-quality coatings and concrete finishes for both residential and commercial projects.' },
  { q: 'How can I get a quote?', a: 'You can use our contact form or call us directly at (209) 741-4620 to discuss your project requirements.' },
  { q: 'What are your operating hours?', a: 'We are open Monday through Friday, from 8:00 AM to 5:00 PM.' }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 selection:bg-blue-100 font-sans" :style="{
    '--brand': '#1d4ed8',
    '--brand-dark': '#1e40af',
    '--brand-soft': '#eff6ff',
    '--brand-ink': '#1e3a8a'
  }">
    <!-- Header -->
    <header class="fixed top-0 z-50 w-full bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight text-slate-900 hover:text-(--brand) transition-colors">
          {{ b?.title || 'US Coatings' }}
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="item in ['Services', 'About', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" 
             class="text-sm font-medium text-slate-600 hover:text-slate-900 transition-colors">
            {{ item }}
          </a>
          <UButton :to="`tel:${cleanPhone(b?.phone)}`" color="primary" class="bg-(--brand) hover:bg-(--brand-dark) rounded-full px-6">
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" class="md:hidden p-2 text-slate-600 outline-hidden" :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="isMenuOpen" class="md:hidden absolute top-20 left-0 w-full bg-white border-b border-slate-100 p-6 flex flex-col gap-4 shadow-xl animate-in fade-in slide-in-from-top-2">
        <a v-for="item in ['Services', 'About', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" 
           @click="isMenuOpen = false" class="text-lg font-medium text-slate-700">
          {{ item }}
        </a>
        <hr class="border-slate-100">
        <UButton :to="`tel:${cleanPhone(b?.phone)}`" block size="lg" class="bg-(--brand)">
          Call Now
        </UButton>
      </div>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="relative pt-32 pb-20 md:pt-48 md:pb-32 overflow-hidden">
        <div class="absolute inset-0 -z-10">
          <img 
            src="https://images.unsplash.com/photo-1581094794329-c8112a89af12?auto=format&fit=crop&q=80&w=1920" 
            alt="Polished concrete floor background"
            class="w-full h-full object-cover opacity-10"
            referrerpolicy="no-referrer"
            fetchpriority="high"
            loading="eager"
          />
          <div class="absolute inset-0 bg-linear-to-b from-white/0 via-white/50 to-white"></div>
        </div>

        <div class="max-w-7xl mx-auto px-4">
          <div class="max-w-3xl">
            <UBadge v-if="b?.category" variant="soft" class="mb-6 bg-(--brand-soft) text-(--brand-ink) border-(--brand-soft) px-3 py-1">
              {{ b.category }} in {{ b?.complete_address?.city }}
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.1] mb-8">
              Precision Coating for High-Performance Floors
            </h1>
            <p class="text-xl text-slate-600 mb-10 text-pretty leading-relaxed">
              {{ b?.title }} delivers professional-grade flooring solutions across Fresno. From commercial facilities to residential garages, we provide durable, aesthetic coatings built to last.
            </p>
            <div class="flex flex-col sm:flex-row items-center gap-4">
              <UButton :to="`tel:${cleanPhone(b?.phone)}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) w-full sm:w-auto px-10 py-4 rounded-full font-bold shadow-lg shadow-blue-200">
                Get a Free Estimate
              </UButton>
              <UButton href="#services" variant="ghost" size="xl" class="text-slate-600 hover:text-slate-900 w-full sm:w-auto">
                Explore Our Services
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 py-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div v-for="(val, label) in { 'Service Areas': b?.complete_address?.city, 'Industry': 'Contractor', 'Schedule': 'Mon - Fri', 'Contact': 'Phone' }" :key="label" class="flex flex-col">
              <span class="text-xs uppercase tracking-widest text-slate-400 font-bold mb-1">{{ label }}</span>
              <span class="text-slate-900 font-semibold">{{ val }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid md:grid-cols-2 gap-16 items-center">
            <div class="relative aspect-square rounded-2xl overflow-hidden shadow-2xl">
              <img 
                src="https://images.unsplash.com/photo-1503387762-592dee58c160?auto=format&fit=crop&q=80&w=1000" 
                alt="Expert worker applying floor coating"
                class="w-full h-full object-cover"
                referrerpolicy="no-referrer"
              />
            </div>
            <div>
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Expertise You Can Walk On</h2>
              <p class="text-lg text-slate-600 mb-8 leading-relaxed">
                At {{ b?.title }}, we understand that a floor is more than just a surface—it's the foundation of your space. Based at {{ b?.address }}, we've established ourselves as Fresno's trusted {{ b?.category }}. 
              </p>
              <div class="space-y-4 mb-8">
                <div v-for="point in ['Custom Finish Options', 'Industrial Strength Materials', 'Local Professional Team']" :key="point" class="flex items-center gap-3">
                  <div class="size-6 rounded-full bg-green-100 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4 text-green-600" />
                  </div>
                  <span class="text-slate-700 font-medium">{{ point }}</span>
                </div>
              </div>
              <UButton href="#contact" variant="outline" size="lg" class="border-slate-200 hover:bg-slate-50 text-slate-900 px-8 rounded-full">
                Learn More About Us
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Our Specialty Services</h2>
            <p class="text-slate-600">Premium flooring and coating solutions tailored to meet the demands of any environment.</p>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="service in services" :key="service.title" class="bg-white p-8 rounded-2xl shadow-xs border border-slate-100 hover:shadow-md transition-all group">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 text-sm leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section class="py-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-3 gap-12">
            <div class="lg:col-span-2 rounded-3xl overflow-hidden shadow-inner border border-slate-100 bg-slate-50 min-h-[400px]">
              <iframe
                v-if="b?.latitude && (b?.longtitude || b?.longitude)"
                width="100%"
                height="100%"
                style="border:0"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_FREE_EMBED&q=${encodeURIComponent(b.address)}`"
                class="grayscale hover:grayscale-0 transition-all duration-700"
              ></iframe>
              <div v-else class="h-full flex items-center justify-center p-8 text-center">
                <div>
                  <UIcon name="i-lucide-map-pin" class="size-12 text-slate-300 mb-4 mx-auto" />
                  <p class="text-slate-900 font-bold">{{ b?.address }}</p>
                  <UButton :to="mapsUrl" variant="link" class="text-(--brand)">Get Directions</UButton>
                </div>
              </div>
            </div>

            <div class="space-y-8">
              <div>
                <h3 class="text-2xl font-bold text-slate-900 mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
                  Operating Hours
                </h3>
                <div class="space-y-3">
                  <div v-for="(hours, day) in b?.open_hours" :key="day" 
                       class="flex justify-between items-center py-2 border-b border-slate-100"
                       :class="{ 'font-bold text-(--brand-ink)': todayDay === day }">
                    <span class="text-slate-600">{{ day }}</span>
                    <span class="text-slate-900">{{ hours?.[0] || 'Closed' }}</span>
                  </div>
                </div>
              </div>
              
              <div class="p-6 bg-(--brand-soft) rounded-2xl border border-blue-100">
                <h4 class="text-(--brand-ink) font-bold mb-2">Service Location</h4>
                <p class="text-sm text-blue-900/70 mb-4">{{ b?.address }}</p>
                <UButton :to="mapsUrl" block class="bg-(--brand) hover:bg-(--brand-dark)">
                  Open in Google Maps
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details v-for="faq in faqs" :key="faq.q" class="group bg-white rounded-xl border border-slate-100 shadow-xs overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-900">{{ faq.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 text-sm leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="bg-white rounded-[2rem] shadow-2xl border border-slate-50 overflow-hidden">
            <div class="grid lg:grid-cols-2">
              <div class="p-8 md:p-16 bg-slate-900 text-white">
                <h2 class="text-4xl font-bold mb-6">Ready to Start?</h2>
                <p class="text-slate-400 mb-12 text-lg">Contact {{ b?.title }} for a consultation on your flooring project. We're here to help you choose the best solution for your space.</p>
                
                <div class="space-y-8">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-full bg-slate-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <p class="text-xs text-slate-500 uppercase tracking-widest font-bold">Call Us</p>
                      <a :href="`tel:${cleanPhone(b?.phone)}`" class="text-xl font-bold hover:text-blue-400 transition-colors">{{ b?.phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-full bg-slate-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <p class="text-xs text-slate-500 uppercase tracking-widest font-bold">Find Us</p>
                      <p class="text-lg font-medium">{{ b?.address }}</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="p-8 md:p-16">
                <form @submit.prevent="submitForm" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off">
                  </div>

                  <div v-if="status === 'success'" class="bg-green-50 border border-green-100 text-green-800 p-6 rounded-xl animate-in zoom-in-95" aria-live="polite">
                    <p class="font-bold mb-2">Message Prepared!</p>
                    <p class="text-sm">Your email application should have opened. If not, please reach out to us at {{ b?.phone }}.</p>
                    <UButton @click="status = 'idle'" variant="link" class="mt-4 text-green-700 p-0">Send another enquiry</UButton>
                  </div>

                  <template v-else>
                    <div class="grid md:grid-cols-2 gap-6">
                      <div class="space-y-2">
                        <label for="name" class="text-sm font-bold text-slate-700">Name</label>
                        <input id="name" v-model="form.name" required type="text" placeholder="Your Name" class="w-full px-4 py-3 rounded-lg border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-blue-100 outline-hidden transition-all">
                      </div>
                      <div class="space-y-2">
                        <label for="email" class="text-sm font-bold text-slate-700">Email</label>
                        <input id="email" v-model="form.email" required type="email" placeholder="email@example.com" class="w-full px-4 py-3 rounded-lg border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-blue-100 outline-hidden transition-all">
                      </div>
                    </div>
                    <div class="space-y-2">
                      <label for="phone" class="text-sm font-bold text-slate-700">Phone (Optional)</label>
                      <input id="phone" v-model="form.phone" type="tel" placeholder="(000) 000-0000" class="w-full px-4 py-3 rounded-lg border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-blue-100 outline-hidden transition-all">
                    </div>
                    <div class="space-y-2">
                      <label for="message" class="text-sm font-bold text-slate-700">Message</label>
                      <textarea id="message" v-model="form.message" required rows="4" placeholder="How can we help with your flooring needs?" class="w-full px-4 py-3 rounded-lg border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-blue-100 outline-hidden transition-all resize-none"></textarea>
                    </div>
                    <div class="pt-4">
                      <UButton type="submit" size="xl" block :loading="status === 'sending'" class="bg-(--brand) hover:bg-(--brand-dark) py-4 rounded-xl font-bold">
                        {{ status === 'sending' ? 'Opening Email...' : 'Request Quote' }}
                      </UButton>
                      <p class="text-[10px] text-slate-400 mt-4 text-center">This form opens your email app with your message ready to send.</p>
                    </div>
                  </template>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 py-20 border-t border-slate-100">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-2">
            <a href="#" class="text-2xl font-bold text-slate-900 mb-6 block">{{ b?.title }}</a>
            <p class="text-slate-500 text-pretty max-w-sm">
              Professional {{ b?.category }} based in Fresno, California. Committed to high-quality craftsmanship and durable surface solutions.
            </p>
          </div>
          <div>
            <h4 class="font-bold text-slate-900 mb-6">Quick Links</h4>
            <nav class="flex flex-col gap-4 text-sm font-medium text-slate-500">
              <a v-for="l in ['Services', 'About', 'Contact']" :key="l" :href="`#${l.toLowerCase()}`" class="hover:text-(--brand)">{{ l }}</a>
            </nav>
          </div>
          <div>
            <h4 class="font-bold text-slate-900 mb-6">Contact</h4>
            <address class="not-italic text-sm text-slate-500 space-y-4">
              <p>{{ b?.address }}</p>
              <p>{{ b?.phone }}</p>
            </address>
          </div>
        </div>
        <div class="pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-slate-400">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
          <p>Fresno's Trusted Flooring Partner</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-40 bg-white/95 backdrop-blur-md border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom,16px)] flex gap-3 shadow-[0_-10px_20px_rgba(0,0,0,0.05)]">
      <UButton :to="`tel:${cleanPhone(b?.phone)}`" size="xl" block class="bg-(--brand) shrink-0 w-1/2">
        <UIcon name="i-lucide-phone" class="mr-2" />
        Call
      </UButton>
      <UButton :to="mapsUrl" size="xl" variant="outline" block class="border-slate-200 text-slate-900 w-1/2">
        <UIcon name="i-lucide-map-pin" class="mr-2" />
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom scroll margin for anchors */
.scroll-mt-24 {
  scroll-margin-top: 6rem;
}
</style>
