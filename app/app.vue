<script setup lang="ts">
const route = useRoute()
const title = computed(() => typeof route.meta.title === 'string' ? route.meta.title : 'SugaCoded')
const description = computed(() => typeof route.meta.description === 'string'
  ? route.meta.description
  : 'Senior full-stack and backend engineering. Substantial software, thoughtful architecture, and independent product development.')
const siteUrl = 'https://sugacoded.app'
const socialImage = `${siteUrl}/og-image.png`
const canonicalUrl = computed(() => `${siteUrl}${route.path.replace(/\/+$/, '')}`)

useHead(() => ({
  htmlAttrs: {
    lang: 'en'
  },

  link: [
    {
      rel: 'icon',
      href: '/favicon.ico'
    },
    {
      key: 'canonical',
      rel: 'canonical',
      href: canonicalUrl.value
    }
  ]
}))

useSeoMeta({
  title,
  description,

  ogType: 'website',
  ogTitle: title,
  ogDescription: description,
  ogUrl: canonicalUrl,
  ogImage: socialImage,

  twitterCard: 'summary_large_image',
  twitterTitle: title,
  twitterDescription: description,
  twitterImage: socialImage
})
</script>

<template>
  <NuxtRouteAnnouncer />
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>
