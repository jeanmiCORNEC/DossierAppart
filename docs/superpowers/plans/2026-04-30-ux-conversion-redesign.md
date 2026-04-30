# UX/UI Conversion Redesign — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Improve conversion on DossierAppart by fixing the two main drop-off points: landing page (no CTA click) and upload page (no upload).

**Architecture:** Pure frontend changes across 9 Vue components. No backend modifications. Each task is independent and produces a working commit. The core flow (Stripe, PDF generation, email delivery) is untouched.

**Tech Stack:** Vue 3 + TypeScript + Inertia.js + Tailwind CSS + lucide-vue-next (already installed)

---

## File Map

| File | Change |
|---|---|
| `resources/js/Components/Landing/StickyMobileCTA.vue` | Add missing `Lock` import |
| `resources/js/Components/Landing/FeatureGrid.vue` | Replace 4 duplicate shield SVGs with distinct lucide icons |
| `resources/js/Components/Landing/NavBar.vue` | Remove country `<select>` (replaced by hero pills) |
| `resources/js/Components/Landing/HeroSection.vue` | New H1, country pills, remove modal, guarantee badge, emit country change |
| `resources/js/Pages/Welcome.vue` | Use v-model on HeroSection, update import, add SEO meta + JSON-LD |
| `resources/js/Components/Landing/HowItWorks.vue` | Rename step 2, add anchor CTA at bottom |
| `resources/js/Components/Landing/TestimonialsSection.vue` | Rewrite as FAQ (remove fictitious testimonials — legal risk) |
| `resources/js/Pages/Upload.vue` | Collapsible doc guide, document counter badge, simplified wording |
| `resources/js/Components/DropZone.vue` | Hide drag text on mobile, make camera button primary on mobile |
| `resources/js/Components/Landing/ProblemSection.vue` | Fix alt text on CNIAVANT/CNIAPRES images |

---

## Task 1: Fix missing Lock import in StickyMobileCTA

**Files:**
- Modify: `resources/js/Components/Landing/StickyMobileCTA.vue`

- [ ] **Step 1: Open the file and verify the error**

  The template uses `<Lock>` but there is no import in `<script setup>`. This causes a console error on mobile.

- [ ] **Step 2: Add the import**

  Replace the entire `<script setup>` block:

  ```vue
  <script setup lang="ts">
  import { router } from '@inertiajs/vue3';
  import { Lock } from 'lucide-vue-next';

  const props = defineProps<{
      paysCode?: string;
  }>();

  const startDossier = () => {
      router.post('/dossiers', { pays_code: props.paysCode || 'FR' });
  };
  </script>
  ```

- [ ] **Step 3: Commit**

  ```bash
  git add resources/js/Components/Landing/StickyMobileCTA.vue
  git commit -m "fix: import Lock icon in StickyMobileCTA"
  ```

---

## Task 2: Fix duplicate icons in FeatureGrid

**Files:**
- Modify: `resources/js/Components/Landing/FeatureGrid.vue`

All 4 feature cards currently use an identical shield SVG path. Replace with distinct lucide icons.

- [ ] **Step 1: Add lucide imports to the script block**

  Replace the empty `<script setup>` with:

  ```vue
  <script setup lang="ts">
  import { ShieldCheck, FileText, Trash2, CreditCard } from 'lucide-vue-next';
  </script>
  ```

- [ ] **Step 2: Replace feature card 1 — Filigrane incrusté**

  Find the first `<div class="flex items-start gap-4 p-6 bg-slate-50 rounded-xl">` block (lines ~19–29) and replace its icon `<div>`:

  ```html
  <div class="w-10 h-10 bg-emerald-100 rounded-lg flex items-center justify-center flex-shrink-0">
    <ShieldCheck class="w-5 h-5 text-emerald-600" />
  </div>
  ```

- [ ] **Step 3: Replace feature card 2 — PDF professionnel**

  Second card icon `<div>`:

  ```html
  <div class="w-10 h-10 bg-blue-100 rounded-lg flex items-center justify-center flex-shrink-0">
    <FileText class="w-5 h-5 text-blue-600" />
  </div>
  ```

- [ ] **Step 4: Replace feature card 3 — Suppression auto**

  Third card icon `<div>`:

  ```html
  <div class="w-10 h-10 bg-purple-100 rounded-lg flex items-center justify-center flex-shrink-0">
    <Trash2 class="w-5 h-5 text-purple-600" />
  </div>
  ```

- [ ] **Step 5: Replace feature card 4 — Paiement sécurisé**

  Fourth card icon `<div>`:

  ```html
  <div class="w-10 h-10 bg-orange-100 rounded-lg flex items-center justify-center flex-shrink-0">
    <CreditCard class="w-5 h-5 text-orange-600" />
  </div>
  ```

- [ ] **Step 6: Commit**

  ```bash
  git add resources/js/Components/Landing/FeatureGrid.vue
  git commit -m "fix: replace duplicate shield icons with distinct lucide icons in FeatureGrid"
  ```

---

## Task 3: Remove country selector from NavBar

**Files:**
- Modify: `resources/js/Components/Landing/NavBar.vue`

The country selector in the navbar becomes redundant once the hero has pills. Remove it.

- [ ] **Step 1: Remove the `<select>` block from the template**

  Remove the entire `<!-- Country Selector -->` div (the `<div class="relative">` containing the `<select>` and the chevron). The right side of the navbar becomes just the CTA button:

  ```html
  <!-- Right side -->
  <div class="flex items-center gap-4">
    <!-- CTA Desktop -->
    <button @click="startDossier"
      class="hidden md:inline-flex items-center px-4 py-2 bg-primary hover:bg-primary-500 text-white text-sm font-semibold rounded-lg transition-all duration-200 hover:scale-105">
      Créer mon dossier
    </button>
  </div>
  ```

- [ ] **Step 2: The script stays as-is**

  `selectedCountry` is still a `defineModel` — it receives the value from `Welcome.vue` and `startDossier()` uses it. No script changes needed.

- [ ] **Step 3: Commit**

  ```bash
  git add resources/js/Components/Landing/NavBar.vue
  git commit -m "refactor: remove redundant country selector from navbar"
  ```

---

## Task 4: Rewrite HeroSection — new H1, country pills, remove modal, guarantee badge

**Files:**
- Modify: `resources/js/Components/Landing/HeroSection.vue`

This is the biggest change. Replace the modal-based country selection with inline pills, rewrite the H1 and subtitle with the double-benefit angle, add the guarantee badge, and emit the selected country back to the parent.

- [ ] **Step 1: Rewrite the script block**

  ```vue
  <script setup lang="ts">
  import { router } from '@inertiajs/vue3';

  const props = defineProps<{
      pays: Array<{
          id: number;
          code: string;
          nom: string;
          actif: boolean;
      }>;
  }>();

  const selectedPaysCode = defineModel<string>('selectedCountry', { default: 'FR' });

  const startDossier = () => {
      router.post('/dossiers', { pays_code: selectedPaysCode.value });
  };

  const getFlag = (code: string) => {
      const flags: { [key: string]: string } = {
          FR: '🇫🇷',
          BE: '🇧🇪',
          CH: '🇨🇭',
      };
      return flags[code] || '🏳️';
  };

  const getCountryName = (code: string) => {
      return props.pays.find(p => p.code === code)?.nom ?? code;
  };
  </script>
  ```

  Key changes vs. current:
  - `showModal` and `openModal` removed — no more modal
  - `selectedPaysCode` is now a `defineModel` so pill selection syncs back to `Welcome.vue`
  - `getCountryName` helper added for the dynamic CTA label

- [ ] **Step 2: Rewrite the left column of the hero grid**

  Replace the entire left column content (from `<!-- Trust Badge -->` through `<!-- Trust Bar -->`) with:

  ```html
  <!-- Left: Text Content -->
  <div class="text-center lg:text-left">

    <!-- Trust Badge -->
    <div class="inline-flex items-center gap-2 px-4 py-2 bg-primary/10 text-primary border border-primary/20 rounded-full text-sm font-medium mb-8">
      <span>🛡️</span>
      <span>SSL · Stripe · RGPD · Hébergé en UE</span>
    </div>

    <!-- H1 -->
    <h1 class="text-4xl sm:text-5xl lg:text-6xl font-display font-extrabold text-secondary leading-tight mb-6">
      Envoyez un dossier de location
      <span class="text-primary">professionnel et infalsifiable</span>
      — en 2 minutes.
    </h1>

    <!-- Subtitle -->
    <p class="text-lg sm:text-xl text-slate-600 mb-8 max-w-xl mx-auto lg:mx-0">
      Filigrane automatique sur chaque document + PDF unique à envoyer.
      Vous vous protégez <strong class="text-secondary">ET</strong> vous impressionnez le propriétaire.
      <strong class="text-secondary">4,9€ une seule fois.</strong>
    </p>

    <!-- Country pills -->
    <div class="mb-6">
      <p class="text-sm text-slate-500 mb-3 text-center lg:text-left">
        Pour quel pays constituez-vous ce dossier ?
      </p>
      <div class="flex flex-col sm:flex-row gap-3 justify-center lg:justify-start">
        <button
          v-for="pays in props.pays"
          :key="pays.code"
          @click="selectedPaysCode = pays.code"
          :class="[
            'flex items-center justify-center gap-2 px-5 py-3 rounded-xl border-2 font-semibold text-sm transition-all min-h-[44px]',
            selectedPaysCode === pays.code
              ? 'bg-primary text-white border-primary shadow-md'
              : 'bg-white text-slate-700 border-slate-200 hover:border-primary/50'
          ]"
        >
          <span class="text-lg">{{ getFlag(pays.code) }}</span>
          <span>{{ pays.nom }}</span>
        </button>
      </div>
    </div>

    <!-- CTA -->
    <div id="start" class="flex flex-col items-center lg:items-start gap-2 mb-6">
      <button @click="startDossier"
        class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 bg-primary hover:bg-primary-500 text-white text-lg font-bold rounded-xl shadow-lg shadow-primary/30 transition-all duration-200 hover:scale-105 min-h-[44px]">
        <span>🚀 Créer mon dossier {{ getFlag(selectedPaysCode) }} {{ getCountryName(selectedPaysCode) }} — 4,9€</span>
      </button>
      <p class="text-xs text-slate-500 italic">
        Sans inscription · Livraison par email
      </p>
    </div>

    <!-- Guarantee badge -->
    <div class="inline-flex items-center gap-2 px-4 py-2 bg-success-light text-success border border-success/20 rounded-lg text-sm font-medium mb-8">
      <span>✅</span>
      <span>PDF reçu dans les 5 minutes suivant votre paiement, ou remboursé</span>
    </div>

    <!-- Trust Bar -->
    <div class="mt-8 pt-8 border-t border-slate-200">
      <p class="text-xs text-slate-400 uppercase tracking-wider mb-4">Sécurisé par</p>
      <div class="flex flex-wrap items-center justify-center lg:justify-start gap-6 text-slate-400">
        <div class="flex items-center gap-2">
          <svg class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/></svg>
          <span class="text-sm font-medium">Stripe</span>
        </div>
        <div class="flex items-center gap-2">
          <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M12 1L3 5v6c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V5l-9-4z"/></svg>
          <span class="text-sm font-medium">SSL</span>
        </div>
        <div class="flex items-center gap-2">
          <span class="text-lg">🇪🇺</span>
          <span class="text-sm font-medium">RGPD</span>
        </div>
        <div class="flex items-center gap-2">
          <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M19.35 10.04C18.67 6.59 15.64 4 12 4 9.11 4 6.6 5.64 5.35 8.04 2.34 8.36 0 10.91 0 14c0 3.31 2.69 6 6 6h13c2.76 0 5-2.24 5-5 0-2.64-2.05-4.78-4.65-4.96z"/></svg>
          <span class="text-sm font-medium">Hetzner</span>
        </div>
      </div>
    </div>
  </div>
  ```

- [ ] **Step 3: Remove the modal entirely**

  Delete the entire `<!-- Country Selection Modal -->` block at the bottom of the template (the `<div v-if="showModal" ...>` and everything inside it).

- [ ] **Step 4: Remove the `-rotate-30` scoped style**

  The `<style scoped>` block contains only `.-rotate-30 { transform: rotate(-30deg); }` which is still used by the right-side visual. Keep it.

- [ ] **Step 5: Commit**

  ```bash
  git add resources/js/Components/Landing/HeroSection.vue
  git commit -m "feat: replace country modal with inline pills, new H1 + guarantee badge in hero"
  ```

---

## Task 5: Update Welcome.vue — v-model binding + SEO meta tags + JSON-LD

**Files:**
- Modify: `resources/js/Pages/Welcome.vue`

- [ ] **Step 1: Rewrite the full file**

  ```vue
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
              "text": "Oui — le filigrane DOSSIER POUR LOCATION UNIQUEMENT prouve votre sérieux et que vous maîtrisez la protection de vos données. De plus en plus de propriétaires et d'agences l'apprécient."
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
      <NavBar :pays="pays" v-model:selectedCountry="selectedCountry" />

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
  ```

  Key changes vs. current:
  - `<Head title="...">` → full `<Head>` block with meta + JSON-LD
  - `HeroSection` now uses `v-model:selectedCountry` (was `:selected-country`)
  - `TestimonialsSection` import and usage unchanged (file will be rewritten in Task 7)

- [ ] **Step 2: Commit**

  ```bash
  git add resources/js/Pages/Welcome.vue
  git commit -m "feat: add SEO meta tags, OG, JSON-LD FAQ schema; wire HeroSection v-model"
  ```

---

## Task 6: Update HowItWorks — rename step 2 + add CTA anchor

**Files:**
- Modify: `resources/js/Components/Landing/HowItWorks.vue`

- [ ] **Step 1: Change step 2 label**

  Find the second step block (the one with `<h3 class="font-semibold text-slate-800 mb-2">Payez</h3>`) and change the `<h3>` and `<p>`:

  ```html
  <h3 class="font-semibold text-slate-800 mb-2">Finalisez pour 4,9€</h3>
  <p class="text-sm text-slate-600">Paiement unique et sécurisé</p>
  ```

- [ ] **Step 2: Replace the bottom `<div class="text-center mt-12">` block**

  Find the existing bottom block:
  ```html
  <div class="text-center mt-12">
    <p class="text-slate-600 mb-4">
      Pas de compte à créer • Suppression automatique sous 24h
    </p>
  </div>
  ```

  Replace with:
  ```html
  <div class="text-center mt-12">
    <p class="text-slate-600 mb-6">
      Pas de compte à créer • Suppression automatique sous 24h
    </p>
    <a href="#start"
      class="inline-flex items-center justify-center gap-2 px-8 py-4 bg-primary hover:bg-primary-500 text-white text-lg font-bold rounded-xl shadow-lg shadow-primary/30 transition-all duration-200 hover:scale-105 min-h-[44px]">
      Essayer maintenant →
    </a>
  </div>
  ```

- [ ] **Step 3: Commit**

  ```bash
  git add resources/js/Components/Landing/HowItWorks.vue
  git commit -m "feat: rename HowItWorks step 2 and add CTA anchor to hero"
  ```

---

## Task 7: Replace TestimonialsSection with FAQ

**Files:**
- Modify: `resources/js/Components/Landing/TestimonialsSection.vue` (full rewrite)

The current file contains 3 fictitious testimonials (Thomas L., Sophie M., Marc D.) and invented stats. This is a legal risk under art. L121-1 Code de la consommation (pratiques commerciales trompeuses). Replace entirely with a static FAQ.

- [ ] **Step 1: Rewrite the entire file**

  ```vue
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
  ```

- [ ] **Step 2: Commit**

  ```bash
  git add resources/js/Components/Landing/TestimonialsSection.vue
  git commit -m "feat: replace fictitious testimonials with FAQ section"
  ```

---

## Task 8: Upload page — guide collapsible + document counter + wording

**Files:**
- Modify: `resources/js/Pages/Upload.vue`

- [ ] **Step 1: Add `showGuide` ref to the script**

  Inside the `// --- State ---` block, add after `showCountryDropdown`:

  ```ts
  const showGuide = ref(false);
  ```

- [ ] **Step 2: Update the page subtitle text**

  Find:
  ```html
  <p class="text-sm text-gray-500 max-w-lg mx-auto">
    Importez vos pièces une par une. Nous appliquons le filigrane instantanément.
  </p>
  ```

  Replace with:
  ```html
  <p class="text-sm text-gray-500 max-w-lg mx-auto">
    Ajoutez vos documents un par un. Nous appliquons le filigrane instantanément.
  </p>
  ```

- [ ] **Step 3: Update the page title wording**

  Find:
  ```html
  <span>Dossier de Location :</span>
  ```

  Replace with:
  ```html
  <span>Votre dossier —</span>
  ```

- [ ] **Step 4: Add the document counter badge + guide collapsible above the DropZone**

  Find `<!-- Dropzone -->` and insert this block **before** it:

  ```html
  <!-- Document counter + guide -->
  <div class="flex items-center justify-between mb-2">
    <button
      type="button"
      @click="showGuide = !showGuide"
      class="text-sm text-indigo-600 hover:text-indigo-800 flex items-center gap-1 transition-colors"
    >
      <span>📋 Quels documents fournir en {{ getFlag(dossier.pays.code) }} {{ dossier.pays.nom }} ?</span>
      <svg class="w-4 h-4 transition-transform" :class="{ 'rotate-180': showGuide }" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
      </svg>
    </button>
    <span class="text-sm font-semibold text-indigo-600 bg-indigo-50 px-3 py-1 rounded-full">
      {{ documents.length }} {{ documents.length <= 1 ? 'document ajouté' : 'documents ajoutés' }}
    </span>
  </div>

  <!-- Guide collapsible -->
  <div v-if="showGuide" class="mb-4 p-4 bg-indigo-50 rounded-xl border border-indigo-100">
    <p class="text-xs text-indigo-700 font-semibold mb-3 uppercase tracking-wide">
      Documents habituellement demandés
    </p>
    <div class="flex flex-wrap gap-2">
      <span
        v-for="type in documentTypes"
        :key="type.id"
        class="text-xs bg-white text-indigo-700 border border-indigo-200 px-3 py-1 rounded-full font-medium"
      >
        {{ type.libelle }}
      </span>
    </div>
    <p class="text-xs text-indigo-500 mt-3 italic">
      💡 Ce n'est qu'un guide — ajoutez les documents demandés par votre propriétaire.
    </p>
  </div>
  ```

- [ ] **Step 5: Update the dropdown placeholder text**

  Find:
  ```html
  <option :value="null">-- Choisir le type de document --</option>
  ```

  Replace with:
  ```html
  <option :value="null">-- Quel type de document ? --</option>
  ```

- [ ] **Step 6: Update the upload button text**

  Find:
  ```html
  <span v-else>Ajouter ce document sécurisé</span>
  ```

  Replace with:
  ```html
  <span v-else>Ajouter ce document</span>
  ```

- [ ] **Step 7: Commit**

  ```bash
  git add resources/js/Pages/Upload.vue
  git commit -m "feat: add collapsible doc guide, document counter and simplified wording on upload page"
  ```

---

## Task 9: DropZone — update text for mobile

**Files:**
- Modify: `resources/js/Components/DropZone.vue`

The camera button already exists and works (`triggerCamera()` with `md:hidden`). The only change needed: the drag-and-drop instruction is meaningless on mobile. Update the `h3` text to be neutral for both platforms.

- [ ] **Step 1: Update the h3 and description text**

  Find:
  ```html
  <h3 class="text-lg font-bold text-gray-900">
    Glissez votre fichier ici
  </h3>
  <p class="text-sm text-gray-500 mt-1">
    JPG, PNG ou PDF (Max 10 Mo)
  </p>
  ```

  Replace with:
  ```html
  <h3 class="text-lg font-bold text-gray-900">
    <span class="hidden sm:inline">Glissez votre fichier ici</span>
    <span class="sm:hidden">Ajoutez votre document</span>
  </h3>
  <p class="text-sm text-gray-500 mt-1">
    JPG, PNG ou PDF · Max 10 Mo
  </p>
  ```

- [ ] **Step 2: Make the camera button full-width on mobile when shown**

  Find the camera button:
  ```html
  <button type="button" @click="triggerCamera"
    class="inline-flex items-center justify-center gap-2 px-4 py-3 bg-blue-50 text-indigo-600 font-semibold rounded-lg hover:bg-blue-100 transition-colors md:hidden">
  ```

  Replace its class with:
  ```html
  <button type="button" @click="triggerCamera"
    class="inline-flex items-center justify-center gap-2 px-4 py-3 bg-blue-50 text-indigo-600 font-semibold rounded-lg hover:bg-blue-100 transition-colors md:hidden min-h-[44px]">
  ```

  Also update the file button class to ensure `min-h-[44px]`:
  ```html
  <button type="button" @click="triggerFileInput"
    class="col-span-1 sm:col-span-2 inline-flex items-center justify-center gap-2 px-4 py-3 bg-blue-50 text-indigo-600 font-semibold rounded-lg hover:bg-blue-100 transition-colors min-h-[44px]">
  ```

- [ ] **Step 3: Commit**

  ```bash
  git add resources/js/Components/DropZone.vue
  git commit -m "feat: adapt DropZone text for mobile, ensure 44px touch targets"
  ```

---

## Task 10: Fix alt text on ProblemSection images

**Files:**
- Modify: `resources/js/Components/Landing/ProblemSection.vue`

- [ ] **Step 1: Update the CNIAVANT image alt text**

  Find:
  ```html
  <img src="/storage/CNIAVANT.png" alt="Carte d'identité non protégée"
  ```

  Replace with:
  ```html
  <img src="/storage/CNIAVANT.png" alt="Carte d'identité sans filigrane — réutilisable et risquée pour votre sécurité"
  ```

- [ ] **Step 2: Update the CNIAPRES image alt text**

  Find:
  ```html
  <img src="/storage/CNIAPRES.png" alt="Carte d'identité sécurisée"
  ```

  Replace with:
  ```html
  <img src="/storage/CNIAPRES.png" alt="Carte d'identité avec filigrane DOSSIER POUR LOCATION UNIQUEMENT — protégée contre la réutilisation"
  ```

- [ ] **Step 3: Commit**

  ```bash
  git add resources/js/Components/Landing/ProblemSection.vue
  git commit -m "seo: improve alt text on ProblemSection images"
  ```

---

## Final verification

- [ ] **Build check**

  ```bash
  npm run build
  ```

  Expected: no TypeScript or Vite errors.

- [ ] **Check JSON-LD is valid**

  Open https://search.google.com/test/rich-results and test the production URL (or paste the JSON-LD content directly). Expected: FAQPage detected, 3 questions listed.

- [ ] **Mobile smoke test**

  Open the landing page on a mobile device (or Chrome DevTools at 390px width). Verify:
  - Country pills stack vertically and are tap-friendly
  - Hero CTA text shows correct country after tapping a pill
  - On the upload page, the DropZone shows "Ajoutez votre document" and the camera button is full-width
  - StickyMobileCTA renders the Lock icon without console errors

- [ ] **Legal check**

  Confirm no fictitious testimonials, invented stats, or fake review counts are anywhere on the page.
