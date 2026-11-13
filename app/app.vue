<template>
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
  </div>
</template>
