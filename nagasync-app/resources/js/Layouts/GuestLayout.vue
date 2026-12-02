<script setup>
import ApplicationLogo from '@/Components/ApplicationLogo.vue';
import GovBanner from '@/Components/GovBanner.vue';
import { Link } from '@inertiajs/vue3';
</script>

<template>
    <div class="relative isolate flex min-h-screen flex-col overflow-hidden bg-ns-canvas">
        <GovBanner />

        <!-- Soft gradient glow behind the card (decorative) -->
        <div class="pointer-events-none absolute inset-0 -z-10" aria-hidden="true">
            <div class="absolute -left-24 -top-24 h-96 w-96 rounded-full bg-[#7C3AAE]/25 blur-3xl"></div>
            <div class="absolute -right-20 top-1/4 h-80 w-80 rounded-full bg-[#FF2B1F]/15 blur-3xl"></div>
            <div class="absolute -bottom-24 left-1/3 h-96 w-96 rounded-full bg-[#FDAB4B]/25 blur-3xl"></div>
        </div>

        <div class="flex flex-1 items-center justify-center px-4 py-10">
            <div class="w-full max-w-md motion-safe:animate-fade-in">
                <div class="flex flex-col items-center text-center">
                    <Link href="/" aria-label="NagaSync home"
                          class="rounded-[1.6rem] bg-[linear-gradient(135deg,#7C3AAE_0%,#FF2B1F_55%,#FDAB4B_100%)] p-[3px] shadow-[0_12px_32px_-8px_rgba(124,58,174,0.55)] transition hover:scale-[1.03] focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ns-violet focus-visible:ring-offset-2 motion-reduce:transition-none">
                        <ApplicationLogo class="h-20 w-20 rounded-[1.4rem] bg-white" />
                    </Link>
                    <h1 class="mt-4 bg-[linear-gradient(100deg,#7C3AAE_0%,#FF2B1F_60%,#FDAB4B_100%)] bg-clip-text text-3xl font-extrabold tracking-tight text-transparent">NagaSync</h1>
                    <p class="mt-1 text-sm text-slate-500">One portal for city and barangay services.</p>
                </div>

                <div class="mt-6 w-full overflow-hidden rounded-3xl border border-white/70 bg-white/85 shadow-[0_24px_60px_-20px_rgba(61,36,112,0.35)] ring-1 ring-ns-mist backdrop-blur-xl">
                    <div class="h-1.5 bg-[linear-gradient(90deg,#7C3AAE_0%,#FF2B1F_55%,#FDAB4B_100%)]" aria-hidden="true"></div>
                    <div class="px-6 py-7 sm:px-8"><slot /></div>
                </div>

                <p class="mt-5 text-center text-xs text-slate-500">
                    <Link :href="route('privacy')" class="underline decoration-slate-300 underline-offset-2 transition hover:text-ns-ink">Privacy notice</Link>
                </p>
            </div>
        </div>
    </div>
</template>