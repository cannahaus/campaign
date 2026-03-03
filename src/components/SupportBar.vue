<template>
  <div class="fixed bottom-0 right-0 bg-primary text-white p-6 rounded-tl-lg shadow-lg z-50 max-w-sm">
    <p class="text-sm font-semibold mb-4">Unterstütze die Kampagne!</p>
    <div class="flex flex-col gap-3">
      <a :href="petitionUrl" target="_blank" rel="noopener" class="btn-primary block text-center">
        Petition unterschreiben
      </a>
      <a :href="fundmeUrl" target="_blank" rel="noopener" class="bg-white text-primary px-4 py-2 rounded font-semibold hover:bg-gray-100 transition block text-center">
        Fundraising unterstützen
      </a>
    </div>
  </div>
</template>

<script setup lang="ts">
const petitionUrl = import.meta.env.VITE_PETITION_URL || 'https://www.openpetition.de'
const fundmeUrl = import.meta.env.VITE_GOFUNDME_URL || 'https://www.gofundme.com'
</script>
