<script setup>
import ApplicationLogo from '@/Components/ApplicationLogo.vue';
import GovBanner from '@/Components/GovBanner.vue';
import { Link } from '@inertiajs/vue3';
</script>

<template>
    <div data-theme="command" class="cc-root flex min-h-screen flex-col">
        <GovBanner />

        <div class="flex flex-1 items-center justify-center px-4 py-10">
            <div class="w-full max-w-md motion-safe:animate-fade-in">
                <div class="flex flex-col items-center text-center">
                    <Link href="/" aria-label="NagaSync home">
                        <ApplicationLogo class="h-20 w-20 rounded-2xl shadow-[0_16px_40px_-12px_rgba(86,197,133,.5)]" />
                    </Link>
                    <h1 class="mt-4 text-2xl font-extrabold tracking-tight">NagaSync</h1>
                    <p class="text-sm text-white/85">One portal for city and barangay services.</p>
                </div>

                <div class="cc-card mt-6 w-full overflow-hidden shadow-[0_30px_80px_-30px_rgba(0,0,0,.9)]">
                    <div class="h-1 bg-[image:var(--cc-grad)]" aria-hidden="true"></div>
                    <div class="px-6 py-6"><slot /></div>
                </div>

                <p class="mt-4 text-center text-xs text-white/85">
                    <Link :href="route('privacy')" class="underline">Privacy notice</Link>
                </p>
            </div>
        </div>
    </div>
</template>