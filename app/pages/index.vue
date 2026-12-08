<script setup lang="ts">
import { ref, computed, onMounted } from '#imports'
import { 
  definePageMeta, 
  useFetch, 
  useHead, 
  useSeoMeta, 
  useSchemaOrg, 
  defineLocalBusiness, 
  defineWebPage, 
  defineOgImage 
} from '#imports'

/**
 * TECHNICAL CONFIGURATION
 * Nuxt 4 & Tailwind v4 Optimized
 */
definePageMeta({
  colorMode: 'light'
})

// Data source configuration
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

/**
 * DATA NORMALIZATION & DEFENSIVE GUARDING
 */
const b = computed(() => {
  const d = liveData.value
  return {
    title: d?.title?.trim() || 'Dental Hub',
    category: d?.category?.trim() || d?.categories?.[0]?.trim() || 'Medical Clinic',
    phone: d?.phone?.trim() || '',
    website: d?.web_site?.trim() || '',
    address: d?.address?.trim() || '',
    city: d?.complete_address?.city?.trim() || 'Karachi',
    borough: d?.complete_address?.borough?.trim() || 'DHA Phase 5',
    street: d?.complete_address?.street?.trim() || '',
    lat: Number.isFinite(Number(d?.latitude)) ? Number(d?.latitude) : null,
    lng: Number.isFinite(Number(d?.longitude || d?.longtitude)) ? Number(d?.longitude || d?.longtitude) : null,
    rating: d?.review_rating || 0,
    reviewCount: d?.review_count || 0,
    reviews: Array.isArray(d?.user_reviews) ? d.user_reviews : [],
    about: Array.isArray(d?.about) ? d.about : [],
    emails: Array.isArray(d?.emails) ? d.emails : [],
    hours: d?.open_hours || {},
    images: Array.isArray(d?.images) ? d.images : []
  }
})

// Helper for cleaned strings
const clean = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')

// Active Attributes
const enabledAttributes = computed(() => {
  return b.value.about
    .flatMap(group => group?.options || [])
    .filter(opt => opt?.enabled === true)
    .map(opt => opt?.name)
})

/**
 * SEO & META DATA
 */
const seoTitle = `${b.value.title} | ${b.value.category} in ${b.value.city}`
const seoDesc = `Professional dental care at ${b.value.title} in ${b.value.borough}, ${b.value.city}. 5-star rated service with ${b.value.reviewCount} patient reviews.`

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image Declarations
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

// Structured Data
useSchemaOrg([
  defineWebPage(),
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.street,
      addressLocality: b.value.city,
      postalCode: liveData.value?.complete_address?.postal_code || '',
      addressCountry: liveData.value?.complete_address?.country || 'PK'
    },
    geo: b.value.lat && b.value.lng ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    aggregateRating: b.value.rating ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

/**
 * UI STATE
 */
const isMenuOpen = ref(false)
const isMounted = ref(false)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  isMounted.value = true
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

/**
 * ACTIONS
 */
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

const handleContact = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }
  
  if (!form.value.name || !form.value.email || !form.value.message) return
  
  const recipient = b.value.emails?.[0] || 'info@dentalhub.com' // Fallback for email app
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

const directionsUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.lat},${b.value.lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
})

const mapEmbedUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_COORDS&q=${b.value.lat},${b.value.lng}`.replace('REPLACE_ME_OR_USE_COORDS', '') 
    // Note: Standard embed requires API key, fallback to static link or simple frame if supported by environment
    return null 
  }
  return null
})
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-teal-100" 
    style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    
    <!-- Accessibility Skip -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white p-4 shadow-xl rounded-lg">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="fixed top-0 w-full z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-xl flex items-center justify-center text-white">
            <UIcon name="i-lucide-stethoscope" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ b.title }}</span>
        </div>

        <!-- Desktop Links -->
        <div class="hidden lg:flex items-center gap-8">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link"
            :href="`#${link.toLowerCase()}`"
            class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link }}
          </a>
          <UButton v-if="b.phone" :to="`tel:${b.phone}`" color="neutral" variant="solid"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white border-none rounded-full px-6 py-2.5 shadow-md shadow-teal-900/10">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="toggleMenu" class="lg:hidden p-2 rounded-lg hover:bg-slate-50 transition-colors"
          aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7 text-slate-700" />
        </button>
      </nav>

      <!-- Mobile Dropdown -->
      <transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" class="lg:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-2xl p-6 flex flex-col gap-4">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link"
            :href="`#${link.toLowerCase()}`" @click="closeMenu"
            class="text-lg font-semibold text-slate-800 p-2">
            {{ link }}
          </a>
          <hr class="border-slate-100">
          <UButton v-if="b.phone" :to="`tel:${b.phone}`" block
            class="bg-(--brand) text-white py-4 rounded-xl text-lg font-bold">
            Call {{ b.phone }}
          </UButton>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative pt-32 pb-20 lg:pt-48 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 space-y-8">
            <div v-if="b.rating > 0" class="inline-flex items-center gap-2 bg-(--brand-soft) px-4 py-2 rounded-full border border-teal-100">
              <div class="flex gap-0.5 text-orange-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" :class="i <= b.rating ? 'fill-current' : 'opacity-30'" />
              </div>
              <span class="text-sm font-bold text-(--brand-ink)">{{ b.rating }} Rating based on {{ b.reviewCount }} reviews</span>
            </div>

            <h1 class="text-5xl lg:text-7xl font-extrabold text-slate-900 leading-[1.1] tracking-tight">
              {{ b.title }}
            </h1>
            
            <p class="text-xl text-slate-600 leading-relaxed max-w-lg text-pretty">
              Professional {{ b.category.toLowerCase() }} in {{ b.borough }}, Karachi. 
              Committed to providing the highest standards of dental care and patient comfort.
            </p>

            <div class="flex flex-col sm:flex-row gap-4 pt-4">
              <UButton v-if="b.phone" :to="`tel:${b.phone}`" size="xl"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white border-none rounded-2xl px-8 shadow-lg shadow-teal-900/20">
                Book Appointment
              </UButton>
              <UButton v-if="b.address" :to="directionsUrl" target="_blank" size="xl" variant="outline"
                class="border-slate-200 text-slate-700 hover:bg-slate-50 rounded-2xl px-8">
                Get Directions
              </UButton>
            </div>
          </div>

          <div class="relative hidden lg:block">
            <!-- Decorative pattern since no images are provided -->
            <div class="aspect-square bg-(--brand-soft) rounded-3xl relative overflow-hidden flex items-center justify-center border border-teal-50">
              <div class="absolute inset-0 opacity-10" style="background-image: radial-gradient(var(--brand) 1px, transparent 1px); background-size: 24px 24px;"></div>
              <UIcon name="i-lucide-sparkles" class="size-64 text-teal-200/50" />
              <div class="absolute -bottom-8 -right-8 size-64 bg-(--brand) rounded-full blur-3xl opacity-10"></div>
            </div>
            <!-- Small floating highlight -->
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-2xl border border-slate-50 max-w-xs animate-bounce">
              <div class="flex gap-4 items-start">
                <div class="bg-blue-50 p-2 rounded-lg">
                  <UIcon name="i-lucide-award" class="size-6 text-blue-600" />
                </div>
                <div>
                  <p class="font-bold text-slate-900">Top Professionals</p>
                  <p class="text-sm text-slate-500">Mentioned by frequent reviewers in Zamzama.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats / Highlights -->
      <section class="py-12 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div v-for="(stat, i) in [
              { label: 'Rating', value: b.rating + '/5', icon: 'i-lucide-star' },
              { label: 'Reviews', value: b.reviewCount, icon: 'i-lucide-users' },
              { label: 'Location', value: b.city, icon: 'i-lucide-map-pin' },
              { label: 'Experience', value: 'High End', icon: 'i-lucide-gem' }
            ]" :key="i" class="text-center space-y-2">
              <div class="size-12 mx-auto bg-white rounded-xl shadow-sm flex items-center justify-center text-(--brand)">
                <UIcon :name="stat.icon" class="size-6" />
              </div>
              <p class="text-2xl font-bold text-slate-900">{{ stat.value }}</p>
              <p class="text-sm text-slate-500 uppercase tracking-widest font-semibold">{{ stat.label }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="space-y-6">
              <h2 class="text-sm font-bold tracking-widest text-(--brand) uppercase">About the Clinic</h2>
              <h3 class="text-4xl font-extrabold text-slate-900 leading-tight">Expert Dental Solutions in the Heart of DHA</h3>
              <p class="text-lg text-slate-600 leading-relaxed">
                {{ b.title }} is a premier {{ b.category.toLowerCase() }} located in Zamzama, Karachi. We pride ourselves on creating a comfortable, patient-centered environment where every individual receives personalized attention and high-quality dental care.
              </p>
              <div class="grid sm:grid-cols-2 gap-4 pt-4">
                <div v-for="attr in enabledAttributes" :key="attr" class="flex items-center gap-3 bg-slate-50 p-4 rounded-xl">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-teal-600 shrink-0" />
                  <span class="font-medium text-slate-700">{{ attr }}</span>
                </div>
              </div>
            </div>
            <div class="bg-slate-100 rounded-3xl p-12 aspect-video flex items-center justify-center relative overflow-hidden">
              <div class="absolute inset-0 opacity-20" style="background-image: url('data:image/svg+xml,%3Csvg width=\'60\' height=\'60\' viewBox=\'0 0 60 60\' xmlns=\'http://www.w3.org/2000/svg\'%3E%3Cg fill=\'none\' fill-rule=\'evenodd\'%3E%3Cg fill=\'%230d9488\' fill-opacity=\'0.4\'%3E%3Cpath d=\'M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z\'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E');"></div>
              <div class="text-center z-10">
                <UIcon name="i-lucide-stethoscope" class="size-20 text-(--brand) mb-4 opacity-50" />
                <p class="text-slate-400 font-medium">Dental Hub Care Center</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-24 overflow-hidden relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 relative z-10">
          <div class="text-center max-w-3xl mx-auto mb-20">
            <h2 class="text-teal-400 font-bold tracking-widest uppercase mb-4">Our Services</h2>
            <h3 class="text-4xl lg:text-5xl font-extrabold mb-6">Comprehensive Care for Your Smile</h3>
            <p class="text-slate-400 text-lg">Specializing in professional medical and dental services tailored to your needs.</p>
          </div>
          
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="service in [
              { title: 'General Dentistry', desc: 'Routine checkups, cleanings, and preventative care to keep your smile healthy.', icon: 'i-lucide-activity' },
              { title: 'Advanced Treatment', desc: 'Specialized dental work mentioned by our satisfied patients for quality results.', icon: 'i-lucide-shield-plus' },
              { title: 'Cosmetic Services', desc: 'Enhance your confidence with professional whitening and aesthetic treatments.', icon: 'i-lucide-sparkles' }
            ]" :key="service.title" class="bg-white/5 border border-white/10 p-8 rounded-3xl hover:bg-white/10 transition-colors group">
              <div class="size-14 bg-teal-500/20 rounded-2xl flex items-center justify-center text-teal-400 mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-8" />
              </div>
              <h4 class="text-2xl font-bold mb-4">{{ service.title }}</h4>
              <p class="text-slate-400 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 scroll-mt-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="flex flex-col md:flex-row justify-between items-end gap-6 mb-16">
            <div class="max-w-xl">
              <h2 class="text-sm font-bold tracking-widest text-(--brand) uppercase mb-4">Selected Reviews</h2>
              <h3 class="text-4xl font-extrabold text-slate-900">What our patients are saying</h3>
            </div>
            <div class="flex items-center gap-4 bg-slate-50 p-4 rounded-2xl">
              <div class="text-3xl font-black text-slate-900">{{ b.rating }}</div>
              <div class="space-y-1">
                <div class="flex text-orange-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-xs font-bold text-slate-500 uppercase tracking-tighter">Average Rating</p>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" 
              class="bg-slate-50 p-8 rounded-3xl border border-slate-100 flex flex-col justify-between hover:shadow-xl transition-shadow">
              <div class="space-y-4">
                <div class="flex gap-1 text-orange-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" :class="i <= (review.Rating || 5) ? 'fill-current' : 'opacity-20'" />
                </div>
                <p class="text-slate-700 italic leading-relaxed">
                  "{{ review.text_original || review.Description || 'Excellent service.' }}"
                </p>
              </div>
              <div class="mt-8 flex items-center gap-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" 
                  class="rounded-full border-2 border-white shadow-sm" />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name || 'Verified Patient' }}</p>
                  <p class="text-xs text-slate-400">{{ review.When }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Contact -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid lg:grid-cols-2 gap-16">
            
            <!-- Contact Form Area -->
            <div class="bg-white p-8 md:p-12 rounded-[2.5rem] shadow-sm border border-slate-100">
              <div class="mb-10">
                <h3 class="text-3xl font-extrabold text-slate-900 mb-2">Book an Appointment</h3>
                <p class="text-slate-500">Appointments are recommended. Send us a message and we'll prepare your consultation.</p>
              </div>

              <form @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input v-model="form.name" type="text" id="name" required placeholder="John Doe"
                      class="w-full bg-slate-50 border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-(--brand) focus:outline-hidden transition-all">
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input v-model="form.email" type="email" id="email" required placeholder="john@example.com"
                      class="w-full bg-slate-50 border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-(--brand) focus:outline-hidden transition-all">
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input v-model="form.phone" type="tel" id="phone" placeholder="+92 ..."
                    class="w-full bg-slate-50 border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-(--brand) focus:outline-hidden transition-all">
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message</label>
                  <textarea v-model="form.message" id="message" required rows="4" placeholder="How can we help you?"
                    class="w-full bg-slate-50 border-slate-200 rounded-xl px-4 py-3 focus:ring-2 focus:ring-(--brand) focus:outline-hidden transition-all"></textarea>
                </div>

                <div class="pt-2">
                  <UButton type="submit" block size="xl" :loading="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-xl font-bold py-4">
                    Send Enquiry
                  </UButton>
                  <p class="text-center text-xs text-slate-400 mt-4">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="bg-teal-50 text-teal-800 p-4 rounded-xl border border-teal-100 text-sm font-medium">
                  Your email app should have opened. If it didn't, please contact us at {{ b.phone }}
                </div>
              </form>
            </div>

            <!-- Details & Map -->
            <div class="flex flex-col gap-12">
              <div class="space-y-8">
                <div>
                  <h3 class="text-2xl font-extrabold text-slate-900 mb-6">Contact Information</h3>
                  <div class="space-y-6">
                    <div v-if="b.address" class="flex gap-4">
                      <div class="size-10 bg-white rounded-lg shadow-sm flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                      </div>
                      <div>
                        <p class="font-bold text-slate-900">Visit Us</p>
                        <p class="text-slate-500 leading-relaxed">{{ b.address }}</p>
                        <a :href="directionsUrl" target="_blank" class="text-sm font-bold text-(--brand) mt-1 inline-block hover:underline">Get Directions →</a>
                      </div>
                    </div>

                    <div v-if="b.phone" class="flex gap-4">
                      <div class="size-10 bg-white rounded-lg shadow-sm flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                      </div>
                      <div>
                        <p class="font-bold text-slate-900">Call Us</p>
                        <p class="text-slate-500">{{ b.phone }}</p>
                        <p class="text-xs text-slate-400 mt-1 uppercase tracking-wider font-bold">Mon - Sun Appointment based</p>
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Map Placeholder / Embed -->
              <div class="grow rounded-[2.5rem] bg-slate-200 overflow-hidden relative border border-slate-100 min-h-[300px]">
                <iframe v-if="b.lat && b.lng"
                  :src="`https://maps.google.com/maps?q=${b.lat},${b.lng}&t=&z=15&ie=UTF8&iwloc=&output=embed`"
                  class="absolute inset-0 w-full h-full border-0 grayscale opacity-80"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"></iframe>
                <div v-else class="absolute inset-0 flex items-center justify-center bg-slate-100 text-slate-400 p-8 text-center">
                  <div class="space-y-2">
                    <UIcon name="i-lucide-map" class="size-12 mx-auto opacity-20" />
                    <p class="font-medium">Map view unavailable for this address.</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="md:col-span-2 space-y-6">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-(--brand) rounded-lg flex items-center justify-center text-white">
                <UIcon name="i-lucide-stethoscope" class="size-5" />
              </div>
              <span class="text-xl font-bold tracking-tight">{{ b.title }}</span>
            </div>
            <p class="text-slate-400 max-w-sm">
              Dedicated medical and dental clinic providing specialized professional services in Karachi. Best-in-class dental work as recognized by our valued patients.
            </p>
          </div>
          <div>
            <h4 class="font-bold mb-6 text-slate-100">Quick Links</h4>
            <ul class="space-y-4 text-slate-400 text-sm">
              <li v-for="l in ['About', 'Services', 'Reviews', 'Contact']" :key="l">
                <a :href="`#${l.toLowerCase()}`" class="hover:text-white transition-colors">{{ l }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold mb-6 text-slate-100">Location</h4>
            <p class="text-slate-400 text-sm leading-relaxed mb-4">
              {{ b.street }}<br>
              {{ b.borough }}<br>
              {{ b.city }}
            </p>
            <p class="text-(--brand) font-bold text-sm">{{ b.phone }}</p>
          </div>
        </div>
        <div class="pt-12 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-slate-500 text-xs">
            &copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.
          </p>
          <div class="flex gap-6">
            <a v-if="liveData?.link" :href="liveData.link" target="_blank" rel="noopener noreferrer" class="text-slate-500 hover:text-white transition-colors">
              <UIcon name="i-lucide-map" class="size-5" />
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Sticky Mobile Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-slate-100 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] z-50 shadow-[0_-8px_30px_rgb(0,0,0,0.12)]">
      <div class="flex gap-4">
        <UButton v-if="b.phone" :to="`tel:${b.phone}`" block class="grow bg-slate-900 text-white rounded-xl h-14 font-bold flex items-center justify-center gap-2">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call
        </UButton>
        <UButton :to="directionsUrl" target="_blank" block class="grow bg-(--brand) text-white rounded-xl h-14 font-bold flex items-center justify-center gap-2 border-none">
          <UIcon name="i-lucide-map-pin" class="size-5" />
          Directions
        </UButton>
      </div>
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

@keyframes bounce-slow {
  0%, 100% { transform: translateY(-5%); animation-timing-function: cubic-bezier(0.8,0,1,1); }
  50% { transform: none; animation-timing-function: cubic-bezier(0,0,0.2,1); }
}

.animate-bounce-slow {
  animation: bounce-slow 3s infinite;
}
</style>
