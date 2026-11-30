<script setup>
import { Landmark } from 'lucide-vue-next';
</script>

<template>
    <!-- Official-site strip shown at the top of every page: the "centralized governance" signature -->
    <div class="border-b border-white/5 bg-black/30 text-[11px] text-white/70">
        <div class="mx-auto flex max-w-7xl items-center gap-2 px-4 py-1.5 sm:px-6">
            <Landmark class="h-3.5 w-3.5 shrink-0 text-[var(--cc-sun)]" aria-hidden="true" />
            <!-- <span class="font-semibold tracking-wide">Republic of the Philippines · City of Naga</span> -->
            <span class="font-semibold tracking-wide">Justine Philip Villarosa · Lead Developer</span>
            <span class="ml-auto hidden sm:inline">Centralized Governance Portal</span>
        </div>
        <div class="h-0.5 bg-[image:var(--cc-grad)]" aria-hidden="true"></div>
    </div>
</template>