<script setup>
import BrandMark from '@/Components/BrandMark.vue';
import { groupNav, useNavigation } from '@/navigation';
import { Link } from '@inertiajs/vue3';
import { Phone } from 'lucide-vue-next';
import { computed } from 'vue';

const { items, tabs, isActive } = useNavigation();
const sections = computed(() => groupNav(items.value));

// Roles that can open /emergency get the red call button in the middle of the mobile bar
const hasEmergency = computed(() => items.value.some((i) => i.key === 'emergency'));

const stripLink = (active) => [
    'relative flex h-14 w-16 flex-col items-center justify-center gap-0.5 rounded-2xl text-[11px] font-semibold transition active:scale-95',
    active ? 'text-[var(--cc-accent)]' : 'text-[var(--cc-muted)] hover:text-white',
];
</script>

<template>
    <!-- Desktop / tablet: floating rail. Icons on md, labels on lg -->
    <nav data-testid="sidenav" aria-label="Primary" class="cc-card fixed bottom-3 left-3 top-3 z-40 hidden w-[4.5rem] flex-col p-2 md:flex lg:w-60">
        <Link :href="route('dashboard')" aria-label="NagaSync home" class="mb-1 flex items-center justify-center gap-3 rounded-2xl px-1 py-2 lg:justify-start lg:px-2">
            <BrandMark />
            <span class="hidden text-base font-extrabold tracking-tight lg:inline">NagaSync</span>
        </Link>

        <div class="scrollbar-none mt-1 flex flex-1 flex-col overflow-y-auto">
            <template v-for="(s, si) in sections" :key="s.label">
                <p class="cc-label hidden px-3.5 pb-1.5 pt-4 lg:block">{{ s.label }}</p>
                <div v-if="si > 0" class="cc-divider mx-2 my-2 lg:hidden"></div>
                <Link v-for="item in s.items" :key="item.key" :href="route(item.route)" :title="item.label"
                      :aria-label="item.label" :aria-current="isActive(item) ? 'page' : undefined"
                      class="cc-nav justify-center px-0 lg:justify-start lg:px-3.5">
                    <component :is="item.icon" class="h-5 w-5 shrink-0" aria-hidden="true" />
                    <span class="hidden truncate lg:inline">{{ item.label }}</span>
                </Link>
            </template>
        </div>
    </nav>

    <!-- Mobile: floating pill with Home, Services | (centre button) | Activity, Profile -->
    <nav data-testid="bottom-nav" aria-label="Primary"
         class="cc-glass fixed inset-x-3 bottom-[calc(0.75rem+env(safe-area-inset-bottom))] z-40 flex h-16 items-center justify-around rounded-3xl border px-2 shadow-[0_20px_40px_-16px_rgba(0,0,0,.9)] md:hidden">
        <Link v-for="t in tabs.left" :key="t.key" :href="route(t.route)" :class="stripLink(isActive(t))" :aria-current="isActive(t) ? 'page' : undefined">
            <component :is="t.icon" class="h-6 w-6" aria-hidden="true" />
            {{ t.label }}
        </Link>

        <!-- Gap for the centre button; carries its label when it is the Emergency button -->
        <span class="flex h-14 w-16 items-end justify-center text-[11px] font-semibold text-[var(--cc-muted)]">
            <template v-if="hasEmergency">Emergency</template>
        </span>

        <Link v-for="t in tabs.right" :key="t.key" :href="route(t.route)" :class="stripLink(isActive(t))" :aria-current="isActive(t) ? 'page' : undefined">
            <component :is="t.icon" class="h-6 w-6" aria-hidden="true" />
            {{ t.label }}
        </Link>
    </nav>

    <!-- Mobile centre button: red call button to Emergency (other roles keep the quick-action button) -->
    <Link v-if="hasEmergency" :href="route('emergency.index')" aria-label="Emergency" data-testid="emergency-fab"
          class="fixed bottom-[calc(2.5rem+env(safe-area-inset-bottom))] left-1/2 z-50 flex h-16 w-16 -translate-x-1/2 items-center justify-center rounded-full bg-gradient-to-b from-red-400 to-red-600 text-white shadow-[0_12px_30px_-6px_rgba(239,68,68,.7)] ring-4 ring-[#08193d] transition duration-150 active:scale-95 md:hidden">
        <Phone class="h-7 w-7" aria-hidden="true" />
    </Link>
</template>