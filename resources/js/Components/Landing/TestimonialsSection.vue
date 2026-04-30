<script setup lang="ts">
const faqs = [
  {
    question: 'Le propriétaire va-t-il accepter un dossier avec filigrane ?',
    answer: 'Oui — le filigrane "DOSSIER POUR LOCATION UNIQUEMENT" prouve votre sérieux et que vous maîtrisez la protection de vos données. De plus en plus de propriétaires et d\'agences l\'apprécient et le demandent.'
  },
  {
    question: 'Mes documents sont-ils en sécurité ?',
    answer: 'Vos fichiers sont chiffrés, hébergés en Europe (Allemagne), et supprimés automatiquement 24h après la génération de votre dossier. Aucun accès humain à vos données.'
  },
  {
    question: 'Et si je ne reçois pas le PDF ?',
    answer: 'Garantie livraison : votre PDF est généré et envoyé par email dans les 5 minutes suivant votre paiement. Si ce n\'est pas le cas, écrivez-nous à contact@dossierappart.fr — remboursement intégral sans question.'
  }
];
</script>

<template>
  <section class="py-16 bg-slate-50 border-t border-slate-200">
    <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">

      <div class="text-center mb-12">
        <h2 class="text-3xl font-display font-bold text-slate-900 mb-4">
          Questions fréquentes
        </h2>
        <p class="text-slate-500">Tout ce que vous devez savoir avant de commencer</p>
      </div>

      <div class="space-y-4">
        <div
          v-for="(faq, index) in faqs"
          :key="index"
          class="bg-white rounded-2xl p-6 border border-slate-100 shadow-sm"
        >
          <h3 class="text-base font-bold text-slate-900 mb-2">
            {{ faq.question }}
          </h3>
          <p class="text-slate-600 text-sm leading-relaxed">
            {{ faq.answer }}
          </p>
        </div>
      </div>

    </div>
  </section>
</template>
