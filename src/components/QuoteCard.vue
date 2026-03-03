<template>
  <div class="bg-white border border-gray-200 rounded-lg p-6 hover:shadow-lg transition">
    <div class="flex gap-4">
      <div class="text-3xl font-bold text-primary">{{ quote.date }}</div>
      <div class="flex-1">
        <p class="text-gray-700 italic mb-3">{{ quote.quote }}</p>
        <p class="text-sm text-gray-600 font-semibold">{{ quote.speaker }}</p>
        <p class="text-xs text-gray-500">{{ quote.role }}</p>
        <a v-if="quote.source_url" :href="quote.source_url" target="_blank" rel="noopener" class="text-xs text-primary hover:underline mt-3 inline-block">
          → {{ quote.source_title }}
        </a>
        <p v-else class="text-xs text-gray-400 mt-3">{{ quote.source_title }}</p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
interface Quote {
  speaker: string
  role: string
  quote: string
  date: string
  source_title: string
  source_url?: string
}

defineProps<{
  quote: Quote
}>()
</script>
