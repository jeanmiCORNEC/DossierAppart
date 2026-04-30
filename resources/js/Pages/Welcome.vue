<script setup lang="ts">
import { ref } from 'vue';
import { Head } from '@inertiajs/vue3';
import NavBar from '@/Components/Landing/NavBar.vue';
import HeroSection from '@/Components/Landing/HeroSection.vue';
import FeatureGrid from '@/Components/Landing/FeatureGrid.vue';
import HowItWorks from '@/Components/Landing/HowItWorks.vue';
import TestimonialsSection from '@/Components/Landing/TestimonialsSection.vue';
import StickyMobileCTA from '@/Components/Landing/StickyMobileCTA.vue';
import AppFooter from '@/Components/AppFooter.vue';
import ProblemSection from '@/Components/Landing/ProblemSection.vue';

defineProps<{
    pays: Array<{
        id: number;
        code: string;
        nom: string;
        actif: boolean;
    }>;
}>();

const selectedCountry = ref('FR');
</script>

<template>
  <Head>
    <title>DossierAppart — Sécurisez votre dossier de location en 2 minutes</title>
    <meta name="description" content="Ajoutez un filigrane indélébile sur vos documents et obtenez un PDF professionnel pour votre dossier de location. Protection contre le vol d'identité. 4,9€ · Sans inscription." />
    <meta property="og:title" content="DossierAppart — Dossier de location sécurisé en 2 min" />
    <meta property="og:description" content="Filigrane automatique, PDF professionnel, données supprimées sous 24h. 4,9€." />
    <meta property="og:type" content="website" />
    <meta property="og:url" content="https://dossierappart.fr" />
    <meta name="twitter:card" content="summary" />
    <meta name="twitter:title" content="DossierAppart — Dossier de location sécurisé" />
    <meta name="twitter:description" content="Filigrane + PDF professionnel en 2 minutes. 4,9€ sans inscription." />
    <script type="application/ld+json">
    {
      "@context": "https://schema.org",
      "@type": "FAQPage",
      "mainEntity": [
        {
          "@type": "Question",
          "name": "Le propriétaire va-t-il accepter un dossier avec filigrane ?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Oui — le filigrane DOSSIER POUR LOCATION UNIQUEMENT prouve votre sérieux et que vous maîtrisez la protection de vos données. De plus en plus de propriétaires et d'agences l'apprécient et le demandent."
          }
        },
        {
          "@type": "Question",
          "name": "Mes documents sont-ils en sécurité ?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Vos fichiers sont chiffrés, hébergés en Europe (Allemagne), et supprimés automatiquement 24h après la génération de votre dossier. Aucun accès humain."
          }
        },
        {
          "@type": "Question",
          "name": "Et si je ne reçois pas le PDF ?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Garantie livraison : votre PDF est généré et envoyé par email dans les 5 minutes suivant votre paiement. Si ce n'est pas le cas, contactez-nous à contact@dossierappart.fr — remboursement intégral sans question."
          }
        }
      ]
    }
    </script>
  </Head>

  <div class="min-h-screen">
    <!-- Navigation -->
    <NavBar v-model:selectedCountry="selectedCountry" />

    <!-- Hero Section -->
    <HeroSection :pays="pays" v-model:selectedCountry="selectedCountry" />

    <!-- Problem/Solution Section -->
    <ProblemSection />

    <!-- Features Grid -->
    <FeatureGrid />

    <!-- How It Works -->
    <HowItWorks />

    <!-- FAQ (replaces testimonials) -->
    <TestimonialsSection />

    <!-- Footer -->
    <AppFooter class="pb-24 md:pb-0" />

    <!-- Sticky Mobile CTA -->
    <StickyMobileCTA :pays-code="selectedCountry" />
  </div>
</template>
