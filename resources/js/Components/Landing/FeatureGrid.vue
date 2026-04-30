<script setup lang="ts">
import { ShieldCheck, FileText, Trash2, CreditCard } from 'lucide-vue-next';
</script>

<template>
    <section class="py-16 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
            <!-- Simple Benefits List -->
            <div class="text-center mb-12">
                <h2 class="text-2xl md:text-3xl font-display font-bold text-slate-800 mb-4">
                    Tout est automatique
                </h2>
                <p class="text-lg text-slate-600">
                    Importez, sécurisez, téléchargez. C'est tout.
                </p>
            </div>

            <!-- Simple Feature List -->
            <div class="grid md:grid-cols-2 gap-6 max-w-2xl mx-auto">
                <div class="flex items-start gap-4 p-6 bg-slate-50 rounded-xl">
                    <div class="w-10 h-10 bg-emerald-100 rounded-lg flex items-center justify-center flex-shrink-0">
                        <ShieldCheck class="w-5 h-5 text-emerald-600" />
                    </div>
                    <div>
                        <h3 class="font-semibold text-slate-800 mb-1">Filigrane incrusté</h3>
                        <p class="text-sm text-slate-600">Impossible à effacer ou modifier</p>
                    </div>
                </div>

                <div class="flex items-start gap-4 p-6 bg-slate-50 rounded-xl">
                    <div class="w-10 h-10 bg-blue-100 rounded-lg flex items-center justify-center flex-shrink-0">
                        <FileText class="w-5 h-5 text-blue-600" />
                    </div>
                    <div>
                        <h3 class="font-semibold text-slate-800 mb-1">PDF professionnel</h3>
                        <p class="text-sm text-slate-600">Un seul fichier, léger et soigné</p>
                    </div>
                </div>

                <div class="flex items-start gap-4 p-6 bg-slate-50 rounded-xl">
                    <div class="w-10 h-10 bg-purple-100 rounded-lg flex items-center justify-center flex-shrink-0">
                        <Trash2 class="w-5 h-5 text-purple-600" />
                    </div>
                    <div>
                        <h3 class="font-semibold text-slate-800 mb-1">Suppression auto</h3>
                        <p class="text-sm text-slate-600">Vos données effacées sous 24h</p>
                    </div>
                </div>

                <div class="flex items-start gap-4 p-6 bg-slate-50 rounded-xl">
                    <div class="w-10 h-10 bg-orange-100 rounded-lg flex items-center justify-center flex-shrink-0">
                        <CreditCard class="w-5 h-5 text-orange-600" />
                    </div>
                    <div>
                        <h3 class="font-semibold text-slate-800 mb-1">Paiement sécurisé</h3>
                        <p class="text-sm text-slate-600">Stripe • SSL • RGPD</p>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>
