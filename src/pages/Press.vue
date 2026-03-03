<template>
  <div>
    <!-- Hero -->
    <section class="bg-gray-50 py-20">
      <div class="max-w-4xl mx-auto px-4">
        <h1 class="text-4xl font-bold text-gray-900 mb-6">Presseberichterstattung</h1>
        <p class="text-xl text-gray-700">Wie andere Medien über die Blockade berichten</p>
      </div>
    </section>

    <!-- Press Cards -->
    <section class="section">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <PressCard v-for="(item, index) in pressItems" :key="index" :item="item" />
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import PressCard from '../components/PressCard.vue'

const pressItems = ref<any[]>([])

onMounted(async () => {
  pressItems.value = await import('../content/press.json').then(m => m.default)
})
</script>
