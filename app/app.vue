
  <!-- <div>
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
  </div> -->
  

<template>
  <div class="q-pa-md">
    <nav class="q-gutter-md row items-center">

      <q-btn color="primary" label="Home" to="/" />

      <q-btn color="secondary" label="Cats" to="/cats" />

      <q-btn color="accent" label="Kittens" to="/kittens" />

      <q-btn
        color="primary"
        label="Nuustik"
        to="/kittens/nuustik"
      />

      <q-btn
        color="secondary"
        label="Any Cat Name"
        to="/kittens/anycatnamehere"
      />

    </nav>

    <NuxtRouteAnnouncer />
    <NuxtPage />

    <p>Hello NUXT</p>
    <Btn />
  </div>
</template>
