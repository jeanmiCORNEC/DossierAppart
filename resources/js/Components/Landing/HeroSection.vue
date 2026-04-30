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

<template>
    <section
        class="relative min-h-screen flex items-center bg-gradient-to-br from-slate-50 via-indigo-50/50 to-white pt-16 overflow-hidden">
        <!-- Background decoration -->
        <div class="absolute inset-0 overflow-hidden">
            <div class="absolute top-1/4 -left-1/4 w-96 h-96 bg-primary/5 rounded-full blur-3xl"></div>
            <div class="absolute bottom-1/4 -right-1/4 w-96 h-96 bg-indigo-100 rounded-full blur-3xl"></div>
        </div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 lg:py-24">
            <div class="grid lg:grid-cols-2 gap-12 items-center">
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

                <!-- Right: Visual Animation -->
                <div class="hidden lg:flex items-center justify-center">
                    <div class="relative">
                        <!-- Document Card -->
                        <div class="bg-white rounded-2xl p-8 shadow-xl border border-slate-100">
                            <div
                                class="w-72 h-44 bg-gradient-to-br from-slate-100 to-slate-200 rounded-xl flex items-center justify-center relative overflow-hidden">
                                <!-- Fake ID card content -->
                                <div class="text-center text-slate-400 text-sm">
                                    <div class="w-16 h-16 mx-auto mb-2 rounded-full bg-slate-300"></div>
                                    <div class="h-2 w-24 mx-auto bg-slate-300 rounded mb-1"></div>
                                    <div class="h-2 w-20 mx-auto bg-slate-300 rounded"></div>
                                </div>

                                <!-- Watermark Overlay -->
                                <div class="absolute inset-0 flex items-center justify-center">
                                    <div
                                        class="transform -rotate-30 text-success font-bold text-sm tracking-wide opacity-80 text-center leading-relaxed">
                                        DOSSIER POUR<br />LOCATION<br />UNIQUEMENT
                                    </div>
                                </div>
                            </div>

                            <!-- Status badge -->
                            <div class="mt-4 flex items-center justify-center gap-2 text-success">
                                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                                    <path
                                        d="M12 1L3 5v6c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V5l-9-4zm-2 16l-4-4 1.41-1.41L10 14.17l6.59-6.59L18 9l-8 8z" />
                                </svg>
                                <span class="font-semibold">Filigrané & Protégé</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>

<style scoped>
.-rotate-30 {
    transform: rotate(-30deg);
}
</style>
