<!-- <template>
 <UApp>
  <div>
    <nav>
      <ul>
        <li><NuxtLink to="/">Home</NuxtLink></li>
        <li><NuxtLink to="/cats">Cats</NuxtLink></li>
        <li><NuxtLink to="/kittens">Kittens</NuxtLink></li>
        <li><NuxtLink to="/kittens/nuustik">Nuustik</NuxtLink></li>
        <li><NuxtLink to="/kittens/anycatnamehere">Any Cat Name</NuxtLink></li>
      </ul>
    </nav>
    <NuxtRouteAnnouncer />
    <NuxtPage />
    <p>Hello NUXT</p>
    <Btn></Btn>
     </UApp>
  </div>
</template> -->

<script setup lang="ts">
import type { NavigationMenuItem } from '@nuxt/ui'

const items = ref<NavigationMenuItem[]>([
  {
    label: 'Home',
    to: '/',
    
  },
  {
    label: 'Cats',
    to: '/cats',
  
  },
  {
    label: 'Kittens',
    to: '/kittens',
   
  },
  {
    label: 'Nuustik',
    to: '/kittens/nuustik',
  },
  {
    label: 'Any Cat Name',
    to: '/kittens/anycatnamehere',
  }
])
</script>

<template>
  <UNavigationMenu :items="items" />
 <NuxtRouteAnnouncer />
    <NuxtPage />
</template>


