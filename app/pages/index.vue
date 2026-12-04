<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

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

const business = {
  title: "Pak Sherazi Foods and Event Management and Chinese Cuisine",
  categories: ["Event planner"],
  category: "Event planner",
  address: "oppo Kohinoor mills Khan market, Peshawar Rd, near Qaim plaza, Naseerabad Rawalpindi, 46000, Pakistan",
  complete_address: {
    borough: "Naseerabad",
    street: "oppo Kohinoor mills Khan market, Peshawar Rd, near Qaim plaza",
    city: "Rawalpindi",
    postal_code: "46000",
    state: "",
    country: "PK"
  },
  phone: "+92 336 8626239",
  latitude: 33.6184416,
  longitude: 72.98288389999999,
  timezone: "Asia/Karachi",
  review_count: 38,
  review_rating: 4.9,
  reviews_per_rating: { "1": 0, "2": 0, "3": 1, "4": 2, "5": 35 },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLevSuqwIh-iYitgCtT-hqlLX40U7ET8tjdpIm5sHrlkc-1aXyPeRQSSGS5d6PrjnvaM9km_gGErRprHgCwUt4a98HHpgsAlCYyb0TuyDPN_eSSnt-oBREfCvAllLn9TDWPN7Rd1=w408-h725-k-no",
  link: "https://www.google.com/maps/place/Pak+Sherazi+Foods+and+Event+Management+and+Chinese+Cuisine/data=!4m7!3m6!1s0x38df97eef88a2803:0x5388bb67a2522ae5!8m2!3d33.6184416!4d72.9828839!16s%2Fg%2F11hdsbqxl4!19sChIJAyiK-O6X3zgR5SpSome7iFM?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Faizan Shahid",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXkLk4tFVFlBjneYb7Qu3Bn-jQ_LOcFC1hPRj8Ye0jYr8GOEYY=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Excellent service  food quality\nRecommended",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLc2FeEIUEcwmnFRKZxtjVjjzPSeF-SUl1zjY3adr8qFBS1XqX_HVv4-uEoEwQIFB9gpliPzhBjnjFXtHRYKCwFP6sPJ90Mccdz7bn1d9isdt75AZYYjv_0Qer7aDw1R5SOJERTq=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLeWCbtt_ngjRVcJmyQShUVIEDa54nvpCULWvUVYa4f4ULpNdXQaDIXFTh0m4EhLbGdOvQEeYK3TVD742NczUjGRN4de_4JkOTEkx423Xe0jRLuRqotqlGHj-N94vX0R-CDLgGgI=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcroWpneFtpfHUM4sswkhjEavTncybymARZ-QP48d4fADuDOIa9GI9X-JYpuT53dlrVeNfWvzQDD5QsUBy2eANupS-lSs-AkeTELflISIFKkaeuJfUndv5CNYqFTYOnFEaGJliF=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfm3rsj7waG9UGbX75q7MoRoH4NLs4VZPqwvN64A241far0URZZxhF1yqK7Z91UtUEoMWZgpetHw8meBkJ1ExfoHi1Gq62O_QrTYAiFo-c4Elq5rKsaxgG9JfU8q__xgp_639RpIA=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfFsiFK86G9xiWhOAKMTvS_ngNxYxol6hYGB6qmbtxLNpfTbdn95vvtk5t_3GkE47EnQY3e7QsKYipDppeQWTmEA-MvjZfj4TTs6-sM8Qp7p1n05_3IxfePqGXZwqkgg-xrMyY=k-no"
      ],
      published_at: "2024-10-21T19:52:23.313283Z"
    },
    {
      Name: "Zunera Jalil",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIma3YvE8db5xIs5NKJ4mo0V7IpCLpRGUlk1gLGiLSVCtj3dRM=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Excellent food and service. Delivered fresh, carefully packed and on time. Strongly recommended.",
      Images: null,
      published_at: "2026-06-08T05:57:39.297689Z"
    },
    {
      Name: "AaQib Mughal",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVCqk0wr36YjCsMgn4oBXQufEYxSzZGOUUNGX90wC3SGtD8wKDX_A=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Food was so good... Highly recommend",
      Images: null,
      published_at: "2025-11-23T10:28:38.520832Z"
    },
    {
      Name: "Samar Abbas Syed Mushhaddi",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXXl-FBVdgkE17GrSzr8d9_2KQFqDXEHthdchQ2bYJlVtmdjoSC=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Delicious food..100% Recommend",
      Images: null,
      published_at: "2025-12-24T10:18:42.048749Z"
    },
    {
      Name: "Syed Tuqeer Shah",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjW6uKAR-txUptrNoUnq63zO_cMfbKqFqPrjzPIkm_n_FWjb7WnDCw=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Amazing and quick service. Food is  good and taste.",
      Images: null,
      published_at: "2024-02-26T14:43:26.097831Z"
    }
  ]
}

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${business.title} | Event Planner & Catering in Rawalpindi`,
  description: `Professional event planning and culinary catering services in Naseerabad, Rawalpindi. Rated 4.9 on Google with 38 reviews. Contact us for your next event.`,
  ogTitle: `${business.title} | Event Planner & Catering in Rawalpindi`,
  ogDescription: `Professional event planning and culinary catering services in Naseerabad, Rawalpindi. Rated 4.9 on Google with 38 reviews.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | Event Planner & Catering in Rawalpindi`,
  twitterDescription: `Professional event planning and culinary catering services in Naseerabad, Rawalpindi. Rated 4.9 on Google with 38 reviews.`
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    image: business.thumbnail,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.state,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    url: business.link,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

const brandColors = {
  '--brand': '#d97706',
  '--brand-dark': '#b45309',
  '--brand-soft': '#fef3c7',
  '--brand-ink': '#92400e'
}

const mobileMenuOpen = ref(false)
const todayStatus = ref<string | null>(null)

const cleanAddress = computed(() => {
  const c = business.complete_address
  const parts = [c.street, c.borough, c.city, c.postal_code].filter(Boolean)
  return parts.join(', ')
})

const telLink = computed(() => {
  const cleaned = business.phone.replace(/[^\+\d]/g, '')
  return `tel:${cleaned}`
})

const directionsLink = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`
})

const embedMapSrc = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
})

const galleryImages = computed(() => {
  const set = new Set<string>()
  if (business.thumbnail) set.add(business.thumbnail)
  for (const r of business.user_reviews) {
    if (r.Images) {
      for (const img of r.Images) {
        set.add(img)
      }
    }
  }
  return Array.from(set).slice(0, 9)
})

const formattedReviews = computed(() => {
  return business.user_reviews.filter(r => r.Description && r.Description.trim().length > 0)
})

const imageLoadErrors = ref<Record<string, boolean>>({})
function handleImageError(url: string) {
  imageLoadErrors.value[url] = true
}

const activeReviewLength = ref<Record<number, boolean>>({})
function toggleReviewExpand(index: number) {
  activeReviewLength.value[index] = !activeReviewLength.value[index]
}

onMounted(() => {
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone })
    const dayName = formatter.format(new Date())
    const hoursToday = business.open_hours[dayName as keyof typeof business.open_hours]
    if (hoursToday && hoursToday.length > 0) {
      todayStatus.value = `${dayName}: ${hoursToday.join(', ')}`
    }
  } catch {
    todayStatus.value = null
  }
})

const currentYear = new Date().getFullYear()
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)" :style="brandColors">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand)">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-lg sm:text-xl font-bold tracking-tight text-gray-900 max-w-xs sm:max-w-md truncate">
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-gray-900 transition-colors">About</a>
          <a href="#services" class="hover:text-gray-900 transition-colors">Services</a>
          <a href="#gallery" class="hover:text-gray-900 transition-colors" v-if="galleryImages.length > 0">Gallery</a>
          <a href="#reviews" class="hover:text-gray-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-gray-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-gray-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a :href="telLink" class="inline-flex items-center gap-2 px-4 py-2.5 text-sm font-medium text-white rounded-full bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call Us</span>
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 rounded-lg text-gray-700 hover:bg-gray-100 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-gray-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">Services</a>
        <a @click="mobileMenuOpen = false" href="#gallery" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900" v-if="galleryImages.length > 0">Gallery</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">Reviews</a>
        <a @click="mobileMenuOpen = false" href="#hours" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">Hours</a>
        <a @click="mobileMenuOpen = false" href="#contact" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">Contact</a>
        <div class="pt-2">
          <a :href="telLink" class="w-full inline-flex justify-center items-center gap-2 px-4 py-3 text-sm font-medium text-white rounded-xl bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-gray-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-star" class="size-3.5 fill-current" />
                <span>{{ business.review_rating }} on Google &middot; {{ business.review_count }} Reviews</span>
              </div>
              
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-gray-900 text-balance">
                {{ business.title }}
              </h1>

              <p class="text-lg text-gray-600 text-pretty leading-relaxed">
                Expert event planning, full-scale event management, and authentic Chinese cuisine located in Naseerabad, Rawalpindi. Highly recommended by guests for exceptional service and food quality.
              </p>

              <div class="flex flex-wrap gap-4 pt-2">
                <a :href="telLink" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 text-base font-medium text-white rounded-xl bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-sm hover:shadow-md focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand)">
                  <UIcon name="i-lucide-phone" class="size-5" />
                  <span>Call Now</span>
                </a>
                <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 text-base font-medium text-gray-700 bg-white border border-gray-300 rounded-xl hover:bg-gray-50 transition-all focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-gray-400">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-gray-500" />
                  <span>Get Directions</span>
                </a>
              </div>

              <div class="pt-4 flex items-center gap-6 text-sm text-gray-500">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>Naseerabad, Rawalpindi</span>
                </div>
                <div class="flex items-center gap-2" v-if="todayStatus">
                  <UIcon name="i-lucide-clock" class="size-4 text-(--brand)" />
                  <span>{{ todayStatus }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 bg-gradient-to-tr from-(--brand)/20 to-transparent rounded-3xl blur-xl opacity-70"></div>
                <div class="relative aspect-3/4 rounded-2xl overflow-hidden shadow-2xl bg-gray-100 border border-gray-200/80">
                  <img 
                    v-if="business.thumbnail && !imageLoadErrors[business.thumbnail]"
                    :src="business.thumbnail" 
                    :alt="`${business.title} – ${business.category}`"
                    width="408"
                    height="725"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    @error="handleImageError(business.thumbnail)"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center text-gray-400 bg-gray-50">
                    <UIcon name="i-lucide-calendar" class="size-16 mb-2 text-gray-300" />
                    <span class="text-sm font-medium">Event Planning & Chinese Cuisine</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-y border-gray-100 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-y md:divide-y-0 md:divide-x divide-gray-100">
            <div class="flex flex-col items-center justify-center p-2">
              <div class="flex items-center gap-1 text-amber-500 mb-1">
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
                <span class="text-xl font-bold text-gray-900">{{ business.review_rating }}</span>
              </div>
              <span class="text-xs font-medium text-gray-500 uppercase tracking-wider">Google Rating</span>
            </div>
            <div class="flex flex-col items-center justify-center p-2">
              <span class="text-xl font-bold text-gray-900 mb-1">{{ business.review_count }}</span>
              <span class="text-xs font-medium text-gray-500 uppercase tracking-wider">Verified Reviews</span>
            </div>
            <div class="flex flex-col items-center justify-center p-2">
              <span class="text-xl font-bold text-gray-900 mb-1">Event Planning</span>
              <span class="text-xs font-medium text-gray-500 uppercase tracking-wider">Primary Service</span>
            </div>
            <div class="flex flex-col items-center justify-center p-2">
              <span class="text-xl font-bold text-gray-900 mb-1">Wheelchair Accessible</span>
              <span class="text-xs font-medium text-gray-500 uppercase tracking-wider">Accessibility Feature</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">About Us</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Professional Event Management & Authentic Chinese Dining
            </h3>
            <p class="text-base text-gray-600 leading-relaxed">
              {{ business.title }} delivers comprehensive event planning services combined with exceptional Chinese cuisine in Rawalpindi. Known for meticulous attention to detail, fresh food quality, and prompt service, we cater to occasions of all sizes.
            </p>
          </div>

          <div class="grid md:grid-cols-2 gap-8 max-w-4xl mx-auto items-center">
            <div class="space-y-6">
              <h4 class="text-lg font-semibold text-gray-900">Key Information & Amenities</h4>
              <ul class="space-y-4">
                <li class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-(--brand-soft) text-(--brand-ink) mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-4" />
                  </div>
                  <div>
                    <strong class="block text-sm font-medium text-gray-900">Location</strong>
                    <span class="text-sm text-gray-600">{{ cleanAddress }}</span>
                  </div>
                </li>
                <li class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-(--brand-soft) text-(--brand-ink) mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-4" />
                  </div>
                  <div>
                    <strong class="block text-sm font-medium text-gray-900">Direct Contact</strong>
                    <a :href="telLink" class="text-sm text-(--brand) hover:underline font-medium">{{ business.phone }}</a>
                  </div>
                </li>
                <li class="flex items-start gap-3" v-for="group in business.about" :key="group.id">
                  <div class="p-1 rounded-full bg-(--brand-soft) text-(--brand-ink) mt-0.5">
                    <UIcon name="i-lucide-star" class="size-4" />
                  </div>
                  <div>
                    <strong class="block text-sm font-medium text-gray-900">{{ group.name }}</strong>
                    <span class="text-sm text-gray-600">
                      {{ group.options.filter(o => o.enabled).map(o => o.name).join(', ') }}
                    </span>
                  </div>
                </li>
              </ul>
            </div>

            <div class="bg-gray-50 border border-gray-100 rounded-2xl p-8 space-y-6">
              <h4 class="text-lg font-semibold text-gray-900">Hours of Operation</h4>
              <div class="space-y-2 text-sm text-gray-600">
                <div v-for="(times, day) in business.open_hours" :key="day" class="flex justify-between py-1.5 border-b border-gray-200/60 last:border-0">
                  <span class="font-medium text-gray-900">{{ day }}</span>
                  <span>{{ times.join(', ') }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 lg:py-28 bg-gray-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Our Expertise</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Services & Specialties
            </h3>
            <p class="text-base text-gray-600">
              Tailored event solutions and culinary excellence backed by consistent 5-star customer feedback.
            </p>
          </div>

          <div class="grid md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div class="bg-white p-8 rounded-2xl border border-gray-100 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-calendar" class="size-6" />
              </div>
              <h4 class="text-xl font-bold text-gray-900">Event Planning & Management</h4>
              <p class="text-sm text-gray-600 leading-relaxed">
                Comprehensive event management services designed to handle every detail seamlessly, ensuring your gatherings are impeccably organized and memorable.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-gray-100 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <h4 class="text-xl font-bold text-gray-900">Authentic Chinese Cuisine</h4>
              <p class="text-sm text-gray-600 leading-relaxed">
                Freshly prepared, carefully packed, and delicious Chinese dishes delivered promptly, praised by our customers for exceptional taste and quality.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section id="gallery" class="py-20 lg:py-28 bg-white" v-if="galleryImages.length > 0">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Visual Showcase</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Photos Shared by Guests on Google
            </h3>
            <p class="text-base text-gray-600">
              Real moments and food captured by visitors and patrons.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="aspect-4/3 rounded-xl overflow-hidden bg-gray-100 border border-gray-200/60 shadow-xs group">
              <img 
                v-if="!imageLoadErrors[img]"
                :src="img" 
                :alt="`Photo shared by guest in a Google review`"
                width="600"
                height="450"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300 motion-reduce:transform-none"
                loading="lazy"
                decoding="async"
                @error="handleImageError(img)"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-gray-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Customer Feedback</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Why Our Clients Recommend Us
            </h3>
            <p class="text-base text-gray-600">
              Based on verified experiences shared by our community on Google.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8 max-w-5xl mx-auto">
            <div class="bg-white p-6 rounded-2xl border border-gray-100 shadow-xs space-y-4">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="text-sm text-gray-600 italic">
                &ldquo;Excellent service and food quality. Recommended.&rdquo;
              </p>
              <div class="text-xs font-medium text-gray-900">&mdash; Faizan Shahid</div>
            </div>

            <div class="bg-white p-6 rounded-2xl border border-gray-100 shadow-xs space-y-4">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="text-sm text-gray-600 italic">
                &ldquo;Excellent food and service. Delivered fresh, carefully packed and on time. Strongly recommended.&rdquo;
              </p>
              <div class="text-xs font-medium text-gray-900">&mdash; Zunera Jalil</div>
            </div>

            <div class="bg-white p-6 rounded-2xl border border-gray-100 shadow-xs space-y-4">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="text-sm text-gray-600 italic">
                &ldquo;Amazing and quick service. Food is good and taste.&rdquo;
              </p>
              <div class="text-xs font-medium text-gray-900">&mdash; Syed Tuqeer Shah</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Google Reviews</h2>
              <h3 class="font-serif text-3xl font-bold tracking-tight text-gray-900">
                Trusted by 38 Reviewers
              </h3>
              <div class="flex items-center gap-4">
                <div class="text-4xl font-bold text-gray-900">{{ business.review_rating }}</div>
                <div>
                  <div class="flex items-center gap-1 text-amber-500 mb-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-sm text-gray-500">Based on {{ business.review_count }} Google reviews</span>
                </div>
              </div>

              <!-- Rating Distribution Bar Chart -->
              <div class="space-y-2 pt-4">
                <div v-for="(count, stars) in business.reviews_per_rating" :key="stars" class="flex items-center gap-3 text-xs text-gray-600">
                  <span class="w-8">{{ stars }} star</span>
                  <div class="flex-1 h-2 bg-gray-100 rounded-full overflow-hidden">
                    <div 
                      class="h-full bg-amber-500 rounded-full" 
                      :style="{ width: `${(Number(count) / business.review_count) * 100}%` }"
                    ></div>
                  </div>
                  <span class="w-6 text-right">{{ count }}</span>
                </div>
              </div>

              <div class="pt-2">
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-sm font-medium text-(--brand) hover:underline">
                  <span>Read all reviews on Google</span>
                  <UIcon name="i-lucide-globe" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 space-y-6">
              <h4 class="text-lg font-semibold text-gray-900">Selected Reviews</h4>
              <div class="space-y-4">
                <div v-for="(review, index) in formattedReviews" :key="index" class="bg-gray-50 p-6 rounded-2xl border border-gray-100 space-y-3">
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <img 
                        v-if="review.ProfilePicture && !imageLoadErrors[review.ProfilePicture]"
                        :src="review.ProfilePicture" 
                        :alt="review.Name"
                        width="40"
                        height="40"
                        class="size-10 rounded-full object-cover"
                        @error="handleImageError(review.ProfilePicture)"
                      />
                      <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-sm">
                        {{ review.Name.charAt(0) }}
                      </div>
                      <div>
                        <h5 class="text-sm font-semibold text-gray-900">{{ review.Name }}</h5>
                        <div class="flex items-center gap-1 text-amber-500 text-xs">
                          <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-3 fill-current" />
                        </div>
                      </div>
                    </div>
                    <span class="text-xs text-gray-400" v-if="review.published_at">
                      {{ new Date(review.published_at).toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) }}
                    </span>
                  </div>

                  <p class="text-sm text-gray-600 whitespace-pre-line leading-relaxed" :class="{ 'line-clamp-3': !activeReviewLength[index] }">
                    {{ review.Description }}
                  </p>

                  <button 
                    v-if="review.Description.length > 120" 
                    @click="toggleReviewExpand(index)" 
                    class="text-xs font-medium text-(--brand) hover:underline focus-visible:outline-hidden"
                  >
                    {{ activeReviewLength[index] ? 'Show less' : 'Read more' }}
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 lg:py-28 bg-gray-50/50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Schedule</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Opening Hours
            </h3>
            <p class="text-base text-gray-600">
              Available to serve you throughout the week.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-gray-100 shadow-xs overflow-hidden p-6 sm:p-8">
            <div class="space-y-4">
              <div v-for="(times, day) in business.open_hours" :key="day" class="flex items-center justify-between py-3 border-b border-gray-100 last:border-0">
                <span class="font-medium text-gray-900">{{ day }}</span>
                <span class="text-sm font-semibold text-(--brand)">{{ times.join(', ') }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us -->
      <section id="visit" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Location & Map</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Visit Our Location
            </h3>
            <p class="text-base text-gray-600">
              {{ cleanAddress }}
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-gray-50 p-8 rounded-2xl border border-gray-100">
              <h4 class="text-lg font-semibold text-gray-900">Contact & Directions</h4>
              <ul class="space-y-4 text-sm text-gray-600">
                <li class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <span>{{ cleanAddress }}</span>
                </li>
                <li class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0" />
                  <a :href="telLink" class="font-medium text-gray-900 hover:text-(--brand)">{{ business.phone }}</a>
                </li>
              </ul>

              <div class="pt-4">
                <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 text-sm font-medium text-white rounded-xl bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
                  <UIcon name="i-lucide-map-pin" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-2xl overflow-hidden border border-gray-200/80 shadow-sm bg-gray-100">
                <iframe 
                  :src="embedMapSrc" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing ${business.title}`"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 lg:py-28 bg-gray-50/50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-8">
          <div class="space-y-4">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Get in Touch</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Ready to Plan Your Event?
            </h3>
            <p class="text-base text-gray-600 max-w-xl mx-auto">
              Contact us directly via phone or visit our location in Rawalpindi for event consultations and orders.
            </p>
          </div>

          <div class="flex flex-wrap justify-center gap-4">
            <a :href="telLink" class="inline-flex items-center gap-2 px-8 py-4 text-base font-medium text-white rounded-xl bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm">
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ business.phone }}</span>
            </a>
            <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-8 py-4 text-base font-medium text-gray-700 bg-white border border-gray-300 rounded-xl hover:bg-gray-50 transition-colors">
              <UIcon name="i-lucide-map-pin" class="size-5 text-gray-500" />
              <span>Get Directions</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-16 border-t border-gray-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 justify-between">
          <div class="space-y-4">
            <h4 class="font-serif text-lg font-bold text-white">{{ business.title }}</h4>
            <p class="text-sm text-gray-400 leading-relaxed max-w-sm">
              Professional event planning and authentic Chinese cuisine in Rawalpindi.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors" v-if="galleryImages.length > 0">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold text-white uppercase tracking-wider">Contact & Location</h4>
            <p class="text-sm text-gray-400">{{ cleanAddress }}</p>
            <p class="text-sm">
              <a :href="telLink" class="text-white hover:underline font-medium">{{ business.phone }}</a>
            </p>
            <div>
              <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 text-xs text-gray-400 hover:text-white transition-colors">
                <UIcon name="i-lucide-globe" class="size-3.5" />
                <span>View on Google Maps</span>
              </a>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-gray-800 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
          <p>&copy; {{ currentYear }} {{ business.title }}. All rights reserved.</p>
          <p>Powered by verified Google Business data &middot; Rated {{ business.review_rating }} / 5.0</p>
        </div>
      </div>
    </footer>
  </div>
</template>
