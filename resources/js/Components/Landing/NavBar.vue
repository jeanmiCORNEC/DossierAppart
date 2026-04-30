<script setup lang="ts">
import { Link, router } from '@inertiajs/vue3';

defineProps<{
    pays: Array<{
        id: number;
        code: string;
        nom: string;
        actif: boolean;
    }>;
}>();

const selectedCountry = defineModel<string>('selectedCountry', { default: 'FR' });

const startDossier = () => {
    router.post('/dossiers', { pays_code: selectedCountry.value });
};

const countryFlags: Record<string, string> = {
    FR: '🇫🇷',
    BE: '🇧🇪',
    CH: '🇨🇭',
};
</script>

<template>
    <nav class="fixed top-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <!-- Logo -->
                <div class="flex-shrink-0 flex items-center">
                    <Link href="/">
                        <img src="/storage/logoHeader.png" alt="DossierAppart" class="h-8 w-auto" />
                    </Link>
                </div>

                <!-- Right side -->
                <div class="flex items-center gap-4">
                    <!-- CTA Desktop -->
                    <button @click="startDossier"
                        class="hidden md:inline-flex items-center px-4 py-2 bg-primary hover:bg-primary-500 text-white text-sm font-semibold rounded-lg transition-all duration-200 hover:scale-105">
                        Créer mon dossier
                    </button>
                </div>
            </div>
        </div>
    </nav>
</template>
