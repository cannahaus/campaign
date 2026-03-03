<template>
  <div>
    <!-- Hero Section -->
    <section class="bg-gradient-to-br from-primary to-red-700 text-white py-24">
      <div class="max-w-4xl mx-auto px-4 text-center">
        <h1 class="text-5xl md:text-6xl font-bold mb-6">SPD Hamburg: Lieber Schwarzmarkt als Bundesrecht</h1>
        <p class="text-xl md:text-2xl mb-12 text-red-100">Das Cannabisgesetz ist verabschiedet und in Kraft. Hamburg setzt es nicht um – bewusst.</p>
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <a href="#petition" class="bg-white text-primary px-8 py-4 rounded-lg font-bold hover:bg-gray-100 transition">
            Petition unterschreiben
          </a>
          <a href="#fundraising" class="border-2 border-white text-white px-8 py-4 rounded-lg font-bold hover:bg-white/10 transition">
            Fundraising unterstützen
          </a>
        </div>
      </div>
    </section>

    <!-- Zitate Section -->
    <section class="section">
      <h2 class="section-title">Zitate: Warum Blockade vor Legalisierung geht</h2>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
        <div>
          <h3 class="text-2xl font-bold text-gray-900 mb-6">Peter Tschentscher (Bügermeister)</h3>
          <div class="space-y-6">
            <QuoteCard v-for="(quote, index) in quotesTschentscher" :key="`t-${index}`" :quote="quote" />
          </div>
        </div>
        <div>
          <h3 class="text-2xl font-bold text-gray-900 mb-6">Behörde für Stadtentwicklung</h3>
          <div class="space-y-6">
            <QuoteCard v-for="(quote, index) in quotesBehoerde" :key="`b-${index}`" :quote="quote" />
          </div>
        </div>
      </div>
    </section>

    <!-- Timeline Section -->
    <section class="section bg-gray-50">
      <h2 class="section-title">Wie Hamburg das Bundesgesetz zerlegt hat</h2>
      <Timeline :items="timelineItems" />
    </section>

    <!-- Facts Section -->
    <section class="section">
      <h2 class="section-title">Die Fakten</h2>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        <div class="border-l-4 border-primary pl-6">
          <h3 class="text-lg font-bold text-gray-900 mb-2">23. Februar 2024</h3>
          <p class="text-gray-700">SPD-Bürgermeister Tschentscher stimmt im Bundestag GEGEN das Cannabisgesetz</p>
        </div>
        <div class="border-l-4 border-primary pl-6">
          <h3 class="text-lg font-bold text-gray-900 mb-2">1. April 2024</h3>
          <p class="text-gray-700">Das Gesetz tritt bundesweit in Kraft – Hamburg kündigt sofort an: Keine Umsetzung</p>
        </div>
        <div class="border-l-4 border-primary pl-6">
          <h3 class="text-lg font-bold text-gray-900 mb-2">März 2026</h3>
          <p class="text-gray-700">Schwarzmarkt floriert. Hamburg hat 0 Genehmigungen erteilt. Mission accomplished.</p>
        </div>
      </div>
    </section>

    <!-- Location Search Section (Optional) -->
    <section class="section bg-gray-50">
      <h2 class="section-title">Es gibt bessere Wege zum Schwarzmarkt</h2>
      <div class="bg-white rounded-lg border border-gray-200 p-8">
        <p class="text-gray-700 mb-6">Du möchtest dennoch einen legalen Standort unterstützen? Das kann Hamburg nicht daran hindern. Die Kriterien für die von der Behörde ignorierte Legalisierung sind:</p>
        <ul class="space-y-3 text-gray-700 mb-8">
          <li class="flex items-start gap-3">
            <span class="text-primary font-bold mt-1">✓</span>
            <span>Fläche: 80–200 m²</span>
          </li>
          <li class="flex items-start gap-3">
            <span class="text-primary font-bold mt-1">✓</span>
            <span>Gewerbe/Industriegebiet</span>
          </li>
          <li class="flex items-start gap-3">
            <span class="text-primary font-bold mt-1">✓</span>
            <span>200m Abstand zu sensiblen Einrichtungen (Schulen, Kindergärten, etc.)</span>
          </li>
          <li class="flex items-start gap-3">
            <span class="text-primary font-bold mt-1">✓</span>
            <span>Zugang zu Starkstrom, Wasser und Sanitär</span>
          </li>
        </ul>
        <a href="mailto:standorte@example.com" class="btn-primary inline-block">
          Hinweis senden
        </a>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import QuoteCard from '../components/QuoteCard.vue'
import Timeline from '../components/Timeline.vue'

const quotesTschentscher = ref<any[]>([])
const quotesBehoerde = ref<any[]>([])
const timelineItems = ref<any[]>([])

onMounted(async () => {
  const quotes = await import('../content/quotes.json').then(m => m.default)
  quotesTschentscher.value = quotes.filter(q => q.speaker === 'Peter Tschentscher')
  quotesBehoerde.value = quotes.filter(q => q.speaker !== 'Peter Tschentscher')

  timelineItems.value = await import('../content/timeline.json').then(m => m.default)
})
</script>
