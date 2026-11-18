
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
