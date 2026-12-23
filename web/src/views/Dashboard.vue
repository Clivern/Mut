<template>
  <div class="app-shell min-h-screen bg-theme-bg">
    <AppNav />

    <main class="w-full px-4 sm:px-6 lg:px-8 py-8 space-y-8">
      <header>
        <h1 class="text-2xl sm:text-3xl font-semibold text-theme-text tracking-tight">
          {{ $t('dashboard.title') }}
        </h1>
        <p class="mt-1 text-sm text-theme-textLight">
          {{ $t('dashboard.subtitle') }}
        </p>
        <p v-if="user?.email" class="mt-2 text-sm text-theme-text">
          {{ $t('dashboard.welcome_back') }}
          <span class="font-medium">{{ user.name || user.email }}</span>
        </p>
      </header>

      <section class="flex flex-col items-center rounded-xl border border-theme-border bg-white px-6 py-16 text-center shadow-sm">
        <span class="flex h-12 w-12 items-center justify-center rounded-full bg-theme-hover text-theme-textLight" aria-hidden="true">
          <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.75">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 13h5l1.5 3h5L16 13h5M5.5 5h13L21 13v6H3v-6z" />
          </svg>
        </span>
        <h2 class="mt-4 text-base font-semibold text-theme-text">{{ $t('dashboard.empty_title') }}</h2>
        <p class="mt-1 max-w-sm text-sm text-theme-textLight">{{ $t('dashboard.empty_desc') }}</p>
      </section>
    </main>
  </div>
</template>

<script setup>
import AppNav from '@/components/AppNav.vue'
import { user } from '@/lib/auth'
</script>
