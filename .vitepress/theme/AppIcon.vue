<script setup lang="ts">
import { computed } from 'vue'
import { appIcons, brandIcons } from './icons'

const props = defineProps<{ name: string }>()

const path = computed(() => appIcons[props.name])
const brand = computed(() => brandIcons[props.name])
</script>

<template>
  <img
    v-if="brand"
    class="app-icon brand-icon"
    :src="brand"
    alt=""
    aria-hidden="true"
  />
  <svg
    v-else-if="path"
    class="app-icon"
    viewBox="0 0 20 20"
    fill="currentColor"
    aria-hidden="true"
  >
    <path :d="path" />
  </svg>
</template>
