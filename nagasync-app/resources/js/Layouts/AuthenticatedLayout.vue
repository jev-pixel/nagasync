<script setup>
import Dropdown from '@/Components/Dropdown.vue';
import DropdownLink from '@/Components/DropdownLink.vue';
import GlobalSearch from '@/Components/GlobalSearch.vue';
import GovBanner from '@/Components/GovBanner.vue';
import QuickActionFab from '@/Components/QuickActionFab.vue';
import SidebarNav from '@/Components/SidebarNav.vue';
import { usePage } from '@inertiajs/vue3';
import { ArrowLeft } from 'lucide-vue-next';
import { computed, onMounted, onUnmounted, ref } from 'vue';

// grid = true lets a page place its own widgets in the 12-column grid (the Dashboard does).
// Every other page is wrapped in one full-width cell, so existing pages keep working unchanged.
defineProps({ grid: { type: Boolean, default: false } });

const ROLE_LABELS = {
    citizen: 'Citizen',
    barangay_staff: 'Barangay Staff',
    city_staff: 'City Hall Staff',
    treasury: 'Treasury Office',
    mdrrmo: 'MDRRMO Responder',
    admin: 'Administrator',
};

const user = computed(() => usePage().props.auth.user);
const initials = computed(() => user.value.name.split(' ').map((p) => p[0]).slice(0, 2).join('').toUpperCase());
const firstName = computed(() => user.value.name.split(' ')[0]);
const roleLabel = computed(() => ROLE_LABELS[user.value.role] ?? 'Account');

// Bikol greeting that follows the time of day
const greeting = computed(() => {
    const h = new Date().getHours();
    return h < 12 ? 'Marhay na aga' : h < 18 ? 'Marhay na hapon' : 'Marhay na banggi';
});

// Home pages get the greeting hero; every other page gets a compact banner with a back arrow
const isHome = computed(() => route().current('dashboard') || route().current('guide.index'));
const back = () => window.history.back();

// Render only one header (and so only one search box) at a time
const query = '(max-width: 767px)';
const isMobile = ref(typeof window !== 'undefined' && window.matchMedia(query).matches);
let mql;
const sync = (e) => (isMobile.value = e.matches);
onMounted(() => { mql = window.matchMedia(query); isMobile.value = mql.matches; mql.addEventListener('change', sync); });
onUnmounted(() => mql?.removeEventListener('change', sync));
</script>

<template>
    <!-- One theme for the whole app: the same tokens the staff command frame uses (see app.css) -->
    <div data-theme="command" class="cc-root min-h-screen">
        <a href="#main" class="sr-only z-[60] rounded-full bg-white px-4 py-2 text-slate-900 focus:not-sr-only focus:fixed focus:left-4 focus:top-4">Skip to content</a>

        <SidebarNav />

        <div class="md:pl-[6.25rem] lg:pl-[16.75rem]">
            <GovBanner />

            <!-- Mobile banner. Home: greeting + search. Inner pages: back arrow + title, then the page's
                 own `mobile-extra` slot (e.g. a calendar) or, if it has none, the search bar. -->
            <div v-if="isMobile" class="relative isolate overflow-hidden rounded-b-3xl px-3 pb-4 pt-3 text-white shadow-[0_20px_40px_-24px_rgba(0,0,0,.9)]">
                <img src="/images/naga/porta-mariae.webp" alt="" aria-hidden="true" fetchpriority="high"
                     class="absolute inset-0 -z-20 h-full w-full object-cover object-center" />
                <div class="absolute inset-0 -z-10 bg-gradient-to-br from-[#003594]/95 via-[#0a5cc0]/75 to-[#00d0ff]/35" aria-hidden="true"></div>
                <div class="absolute inset-0 -z-10 bg-gradient-to-t from-[#001a4d]/60 via-transparent to-transparent" aria-hidden="true"></div>
                <div class="absolute inset-x-0 bottom-0 h-0.5 bg-[image:var(--cc-grad)]" aria-hidden="true"></div>

                <template v-if="isHome">
                    <div class="pb-3 pt-6">
                        <p class="cc-label !text-white/70">NagaSync · {{ roleLabel }}</p>
                        <h1 class="mt-1 text-2xl font-extrabold leading-tight tracking-tight">{{ greeting }}, {{ firstName }}</h1>
                    </div>
                    <GlobalSearch placeholder="What would you like to do today?" />
                </template>

                <template v-else>
                    <div class="flex items-center gap-2 pb-2">
                        <button type="button" aria-label="Go back" @click="back"
                                class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-white/15 backdrop-blur transition active:scale-95">
                            <ArrowLeft class="h-5 w-5" aria-hidden="true" />
                        </button>
                        <h1 class="min-w-0 flex-1 truncate text-lg font-bold"><slot name="header" /></h1>
                    </div>
                    <slot name="mobile-extra">
                        <GlobalSearch placeholder="What would you like to do today?" />
                    </slot>
                </template>
            </div>

            <!-- Desktop / tablet header -->
            <header v-else class="cc-glass sticky top-0 z-30 border-b px-4 py-3 sm:px-6">
                <div class="flex flex-wrap items-center gap-3">
                    <div class="min-w-0 flex-1">
                        <p class="cc-label">NagaSync · {{ roleLabel }}</p>
                        <div class="text-xl font-bold leading-tight tracking-tight"><slot name="header" /></div>
                    </div>

                    <GlobalSearch class="w-80" />

                    <Dropdown align="right" width="48">
                        <template #trigger>
                            <button type="button" aria-label="Account menu"
                                    class="flex h-11 w-11 items-center justify-center rounded-xl bg-[image:var(--cc-grad)] text-sm font-bold text-[#052414] shadow-[0_8px_20px_-8px_rgba(86,197,133,.7)] transition hover:scale-105 active:scale-95 motion-reduce:transition-none">
                                {{ initials }}
                            </button>
                        </template>
                        <template #content>
                            <div class="border-b px-4 py-2 text-xs text-[var(--cc-muted)]">
                                <p class="font-semibold text-[var(--cc-text)]">{{ roleLabel }}</p>
                                {{ user.email }}
                            </div>
                            <DropdownLink :href="route('profile.edit')">Profile</DropdownLink>
                            <DropdownLink :href="route('logout')" method="post" as="button">Log Out</DropdownLink>
                        </template>
                    </Dropdown>
                </div>
            </header>

            <main id="main" class="mx-auto grid max-w-[90rem] grid-cols-12 gap-4 p-3 pb-32 sm:gap-6 sm:p-6 sm:pb-32 md:pb-8">
                <div v-if="!grid" class="col-span-12"><slot /></div>
                <slot v-else />
            </main>
        </div>

        <QuickActionFab />
    </div>
</template>