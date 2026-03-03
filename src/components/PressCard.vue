<template>
  <div class="bg-white border border-gray-200 rounded-lg p-6 hover:shadow-lg transition">
    <div class="mb-4">
      <p class="text-sm text-gray-500 font-semibold">{{ item.date }}</p>
      <p class="text-xs text-gray-400">{{ item.medium }}</p>
    </div>
    <h3 class="text-lg font-semibold text-gray-900 mb-4">{{ item.title }}</h3>
    <a :href="item.source_url" target="_blank" rel="noopener" class="text-primary hover:underline font-semibold text-sm">
      Zum Artikel ↗
    </a>
  </div>
</template>

<script setup lang="ts">
interface PressItem {
  medium: string
  title: string
  date: string
  source_url: string
}

defineProps<{
  item: PressItem
}>()
</script>
