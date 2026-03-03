<template>
  <div class="min-h-screen flex flex-col bg-white">
    <!-- Satire Badge Header -->
    <div class="bg-red-600 text-white text-center py-2 text-sm font-semibold">
      ⚠️ SATIRE / PARODIE – NICHT OFFIZIELL | SPD Hamburg bevorzugt Schwarzmarkt
    </div>

    <!-- Header -->
    <header class="border-b border-gray-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex justify-between items-center">
        <h1 class="text-2xl font-bold text-primary">SPD Schwarzmarkt</h1>
        <ul class="flex gap-8">
          <li><RouterLink to="/" class="text-gray-700 hover:text-primary transition">Home</RouterLink></li>
          <li><RouterLink to="/about" class="text-gray-700 hover:text-primary transition">Über</RouterLink></li>
          <li><RouterLink to="/presse" class="text-gray-700 hover:text-primary transition">Presse</RouterLink></li>
        </ul>
      </nav>
    </header>

    <!-- Main Content -->
    <main class="flex-1">
      <RouterView />
    </main>

    <!-- Support Bar -->
    <SupportBar />

    <!-- Footer -->
    <footer class="bg-gray-900 text-white mt-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mb-8">
          <div>
            <h3 class="font-semibold mb-4">Über diese Seite</h3>
            <p class="text-sm text-gray-400">Diese Website ist Satire/Parodie und steht in keiner Verbindung zur SPD, dem Senat der Freien und Hansestadt Hamburg oder dem Bezirksamt Hamburg-Mitte.</p>
          </div>
          <div>
            <h3 class="font-semibold mb-4">Kontakt</h3>
            <p class="text-sm text-gray-400">Hinweise und Feedback unter: <a href="mailto:info@example.com" class="text-primary hover:underline">info@example.com</a></p>
          </div>
          <div>
            <h3 class="font-semibold mb-4">Impressum</h3>
            <p class="text-sm text-gray-400"><RouterLink to="/impressum" class="text-primary hover:underline">Impressum</RouterLink> | <RouterLink to="/datenschutz" class="text-primary hover:underline">Datenschutz</RouterLink></p>
          </div>
        </div>
        <div class="border-t border-gray-800 pt-8 text-center text-sm text-gray-400">
          <p>&copy; 2024. Alle Inhalte sind Satire.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
import SupportBar from './components/SupportBar.vue'
</script>

<style>
:root {
  --color-primary: #D41F1F;
}

body {
  margin: 0;
  padding: 0;
}
</style>
