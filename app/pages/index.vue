<template>
  <div>
    <HeroSection />
    <TrustBar />
    <AboutMission />
    <EwasteEducation />
    <FeaturesOverview />
    <ScrapCatalog />
    <ProcessTimeline />
    <BlogSection />
    <Testimonials />
    <FAQSection />
    <ContactForm />
  </div>
</template>

<script setup lang="ts">
useHead({
  title: 'MahaEwaste - Certified E-Waste Recyclers in Mumbai & Pune',
  meta: [
    { name: 'description', content: 'Authorized e-waste management company serving Mumbai, Pune, and Maharashtra. Best prices for IT scrap, secure data destruction, and EPR compliance services.' },
    { property: 'og:title', content: 'MahaEwaste - Certified E-Waste Recyclers in Mumbai & Pune' },
    { property: 'og:description', content: 'We buy old laptops, servers, batteries, and industrial machinery. ISO Certified & Govt Authorized.' },
    { property: 'og:type', content: 'website' },
    { property: 'og:url', content: 'https://mahaewaste.com' },
    { property: 'og:image', content: 'https://mahaewaste.com/og-image.png' }, // Ideally you should add a real OG image
    { name: 'twitter:card', content: 'summary_large_image' }
  ],
  script: [
    {
      type: 'application/ld+json',
      children: JSON.stringify({
        "@context": "https://schema.org",
        "@type": "RecyclingCenter",
        "name": "MahaEwaste",
        "image": "https://mahaewaste.com/logo.png",
        "@id": "https://mahaewaste.com",
        "url": "https://mahaewaste.com",
        "telephone": "+917507078198",
        "priceRange": "₹₹",
        "address": {
          "@type": "PostalAddress",
          "streetAddress": "Shop no 11, Balaji Palace, behind axis bank, Pandhari Nagar, Kharadi",
          "addressLocality": "Pune",
          "addressRegion": "Maharashtra",
          "postalCode": "411014",
          "addressCountry": "IN"
        },
        "geo": {
          "@type": "GeoCoordinates",
          "latitude": 18.5526203,
          "longitude": 73.9380325
        },
        "openingHoursSpecification": {
          "@type": "OpeningHoursSpecification",
          "dayOfWeek": [
            "Monday",
            "Tuesday",
            "Wednesday",
            "Thursday",
            "Friday",
            "Saturday"
          ],
          "opens": "09:00",
          "closes": "19:00"
        },
        "sameAs": [
          "https://facebook.com/mahaewaste",
          "https://instagram.com/mahaewaste",
          "https://linkedin.com/company/mahaewaste"
        ]
      })
    }
  ]
})
</script>
