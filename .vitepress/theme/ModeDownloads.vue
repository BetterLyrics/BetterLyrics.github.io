<script setup lang="ts">
withDefaults(defineProps<{
  bundleUrl: string
  modeUrl: string
  layoutUrl?: string
  bundleLabel: string
  modeLabel: string
  layoutLabel?: string
}>(), {
  layoutUrl: '',
  layoutLabel: ''
})
</script>

<template>
  <div class="mode-downloads">
    <a :href="bundleUrl" download class="mode-download-both-link">{{ bundleLabel }}</a>
    <a :href="modeUrl" download>{{ modeLabel }}</a>
    <a v-if="layoutUrl" :href="layoutUrl" download>{{ layoutLabel }}</a>
  </div>
</template>
