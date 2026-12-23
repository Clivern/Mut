<template>
  <svg
    xmlns="http://www.w3.org/2000/svg"
    viewBox="0 0 512 512"
    :role="alt ? 'img' : 'presentation'"
    :aria-label="alt || undefined"
    :aria-hidden="alt ? undefined : true"
  >
    <rect x="100" y="130" width="230" height="230" rx="40" fill="currentColor" />
    <rect x="182" y="212" width="230" height="230" rx="40" fill="#D93A3A" />
  </svg>
</template>

<script setup>
defineProps({
  alt: {
    type: String,
    default: ''
  }
})
</script>
