<template>
  <div class="relative">
    <!-- Timeline Line -->
    <div class="absolute left-6 top-0 bottom-0 w-1 bg-primary"></div>

    <!-- Timeline Items -->
    <div class="space-y-12">
      <div v-for="(item, index) in items" :key="index" class="relative pl-20">
        <!-- Dot -->
        <div class="absolute left-0 w-14 h-14 bg-white border-4 border-primary rounded-full flex items-center justify-center">
          <div class="w-3 h-3 bg-primary rounded-full"></div>
        </div>

        <!-- Content -->
        <div class="bg-gray-50 border border-gray-200 rounded-lg p-6">
          <p class="text-sm font-semibold text-primary">{{ formatDate(item.date) }}</p>
          <h3 class="text-xl font-bold text-gray-900 mt-2">{{ item.title }}</h3>
          <p class="text-gray-700 mt-2">{{ item.description }}</p>
          <a v-if="item.source_url" :href="item.source_url" target="_blank" rel="noopener" class="text-primary hover:underline text-sm mt-4 inline-block font-semibold">
            Quelle ↗
          </a>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
interface TimelineItem {
  date: string
  title: string
  description: string
  source_title?: string
  source_url?: string
}

defineProps<{
  items: TimelineItem[]
}>()

const formatDate = (dateStr: string) => {
  const date = new Date(dateStr)
  return date.toLocaleDateString('de-DE', { year: 'numeric', month: 'long', day: 'numeric' })
}
</script>
