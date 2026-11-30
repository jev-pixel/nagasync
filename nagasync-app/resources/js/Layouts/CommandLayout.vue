<script setup>
/**
 * Command frame for staff roles (admin, city_staff, barangay_staff).
 * Zones: glass top bar (4rem) | floating left nav | main workspace | right context panel | status bar (2rem)
 *
 *   <CommandLayout :alert-count="n">
 *     <template #header>Page title</template>      (optional, rendered at the top of the workspace)
 *     ...page content...
 *     <template #context> <ContextPanel v-if="selected" ... /> </template>
 *   </CommandLayout>
 *
 * Navigation comes from useNavigation() so role lists stay in one place.
 * Optional live badges: share `badges: { queue: 4, dispatch: 1 }` from HandleInertiaRequests.
 * The dark theme is scoped by data-theme="command" (tokens live in app.css).
 */
import StatusBar from '@/Components/StatusBar.vue';
import { groupNav, useNavigation } from '@/navigation';
import { Link, router, usePage } from '@inertiajs/vue3';
import { Bell, ChevronsLeft, ChevronsRight, CornerDownLeft, LogOut, MoreHorizontal, Search, Sparkles, UserRound, X } from 'lucide-vue-next';
import { computed, nextTick, onMounted, onUnmounted, provide, ref, watch } from 'vue';

defineProps({ alertCount: { type: Number, default: 0 } });

const page = usePage();
const user = computed(() => page.props.auth.user);
const badges = computed(() => page.props.badges ?? {});

const ROLE_LABELS = {
    admin: 'Administrator',
    city_staff: 'City Hall Clerk',
    barangay_staff: 'Barangay Staff',
    treasury: 'Treasurer',
    mdrrmo: 'MDRRMO Dispatcher',
};
const roleLabel = computed(() => ROLE_LABELS[user.value?.role] ?? 'Staff');
const initials = computed(() => (user.value?.name ?? '?').split(' ').filter(Boolean).map((p) => p[0]).slice(0, 2).join('').toUpperCase());

const { items, pinned, isActive } = useNavigation();

// A route missing from Ziggy (e.g. a renamed one) is skipped instead of crashing the whole frame
const routeExists = (name) => {
    try { return route().has(name); } catch { return false; }
};

const navItems = computed(() =>
    items.value
        .filter((i) => routeExists(i.route))
        .map((i) => ({ ...i, href: route(i.route), active: isActive(i) })),
);

const sections = computed(() => groupNav(navItems.value));

const pinnedItems = computed(() =>
    pinned.value.map((p) => navItems.value.find((i) => i.key === p.key)).filter(Boolean),
);

const alertsHref = computed(() => navItems.value.find((i) => i.route === 'dispatch.index')?.href ?? null);
const homeHref = computed(() => navItems.value.find((i) => i.key === 'dashboard')?.href ?? '/');

/* Collapsible sidebar (lg and up); remembered between visits */
const collapsed = ref(false);
onMounted(() => { try { collapsed.value = localStorage.getItem('cc-nav') === '1'; } catch { /* storage blocked */ } });
const toggleNav = () => {
    collapsed.value = !collapsed.value;
    try { localStorage.setItem('cc-nav', collapsed.value ? '1' : '0'); } catch { /* storage blocked */ }
};
const labelCls = computed(() => (collapsed.value ? 'hidden' : 'hidden lg:inline'));
const itemCls = computed(() => ['justify-center px-0', collapsed.value ? 'lg:justify-center lg:px-0' : 'lg:justify-start lg:px-3.5']);
const navWidth = computed(() => (collapsed.value ? 'lg:w-[4.5rem]' : 'lg:w-60'));
const mainPad = computed(() => (collapsed.value ? 'lg:pl-[6.25rem]' : 'lg:pl-[16.75rem]'));

/* Panel reservation: ContextPanel flips this to true while it is mounted */
const panelOpen = ref(false);
provide('cc-panel-open', panelOpen);

/* Account menu */
const menuOpen = ref(false);

/* Command palette (Ctrl/Cmd+K or "/"): pages now, records and assistant later */
const paletteOpen = ref(false);
const query = ref('');
const cursor = ref(0);
const input = ref(null);
const palette = ref(null);
const results = computed(() => {
    const q = query.value.trim().toLowerCase();
    return navItems.value.filter((i) => !q || i.label.toLowerCase().includes(q));
});

let opener = null;
const openPalette = async () => {
    opener = document.activeElement;
    paletteOpen.value = true;
    query.value = '';
    cursor.value = 0;
    await nextTick();
    input.value?.focus();
};
const closePalette = () => {
    paletteOpen.value = false;
    opener?.focus?.();
    opener = null;
};

const FOCUSABLE = 'a[href],button:not([disabled]):not([tabindex="-1"]),input:not([disabled])';
const trap = (e) => {
    if (e.key !== 'Tab' || !palette.value) return;
    const els = [...palette.value.querySelectorAll(FOCUSABLE)];
    if (!els.length) return;
    const first = els[0], last = els[els.length - 1];
    if (e.shiftKey && document.activeElement === first) { e.preventDefault(); last.focus(); }
    else if (!e.shiftKey && document.activeElement === last) { e.preventDefault(); first.focus(); }
};
const move = (d) => {
    if (!results.value.length) return;
    cursor.value = (cursor.value + d + results.value.length) % results.value.length;
};
const go = () => {
    const hit = results.value[cursor.value];
    if (hit) { closePalette(); router.visit(hit.href); }
};
watch(cursor, async () => {
    await nextTick();
    palette.value?.querySelector('[aria-selected="true"]')?.scrollIntoView({ block: 'nearest' });
});

const onGlobalKey = (e) => {
    const typing = ['INPUT', 'TEXTAREA', 'SELECT'].includes(document.activeElement?.tagName);
    if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'k') { e.preventDefault(); openPalette(); }
    else if (e.key === '/' && !typing && !paletteOpen.value) { e.preventDefault(); openPalette(); }
    else if (e.key === 'Escape') menuOpen.value = false;
};
onMounted(() => window.addEventListener('keydown', onGlobalKey));
onUnmounted(() => window.removeEventListener('keydown', onGlobalKey));
</script>

<template>
    <div data-theme="command" class="cc-root min-h-screen">
        <a href="#cc-main"
           class="sr-only focus:not-sr-only focus:fixed focus:left-3 focus:top-3 focus:z-[60] focus:rounded-lg focus:bg-white focus:px-3 focus:py-2 focus:text-sm focus:font-semibold focus:text-slate-900">
            Skip to content
        </a>

        <!-- TOP COMMAND BAR -->
        <header class="cc-glass fixed inset-x-0 top-0 z-40 h-16 border-b">
            <div class="flex h-full items-center gap-3 px-3 sm:px-4">
                <Link :href="homeHref" :class="['flex shrink-0 items-center gap-2.5 rounded-xl', navWidth]" aria-label="NagaSync home">
                    <span class="flex h-9 w-9 shrink-0 items-center justify-center rounded-xl bg-[var(--cc-brand)] shadow-[0_6px_18px_-6px_rgba(255,165,31,.7)]">
                        <svg viewBox="0 0 40 40" class="h-6 w-6" aria-hidden="true"><path d="M12 29V11l16 18V11" fill="none" stroke="#1e1b3a" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round" /></svg>
                    </span>
                    <span v-if="!collapsed" class="hidden leading-tight lg:block">
                        <span class="block text-sm font-bold tracking-tight">NagaSync</span>
                        <span class="cc-label !text-[10px]">Command Center</span>
                    </span>
                </Link>

                <!-- Search is the visual centerpiece -->
                <div class="mx-auto min-w-0 flex-1 md:max-w-2xl">
                    <button type="button" class="cc-search" aria-label="Ask, search, or run a command" @click="openPalette">
                        <Sparkles class="h-4 w-4 shrink-0 text-[var(--cc-accent)]" aria-hidden="true" />
                        <span class="flex-1 truncate">Ask, search, or run a command</span>
                        <kbd class="cc-kbd hidden sm:inline">Ctrl K</kbd>
                    </button>
                </div>

                <Link v-if="alertsHref" :href="alertsHref"
                      :aria-label="alertCount ? `${alertCount} alerts, open dispatch` : 'Alerts, open dispatch'"
                      class="relative flex h-10 w-10 shrink-0 items-center justify-center rounded-xl text-[var(--cc-muted)] transition hover:bg-white/10 hover:text-white">
                    <Bell class="h-5 w-5" aria-hidden="true" />
                    <span v-if="alertCount" class="cc-badge absolute -right-0.5 -top-0.5 !h-4 !min-w-4 !text-[10px]">{{ alertCount > 99 ? '99+' : alertCount }}</span>
                </Link>

                <!-- Account menu -->
                <div class="relative shrink-0">
                    <button type="button" :aria-expanded="menuOpen" aria-haspopup="menu" aria-label="Account menu" @click="menuOpen = !menuOpen"
                            class="flex items-center gap-2.5 rounded-xl p-1 pr-1 transition hover:bg-white/10 sm:pr-3">
                        <span class="flex h-9 w-9 items-center justify-center rounded-lg bg-[image:var(--cc-grad)] text-xs font-bold text-[#04121a]">{{ initials }}</span>
                        <span class="hidden text-left leading-tight sm:block">
                            <span class="block max-w-[9rem] truncate text-sm font-semibold">{{ user?.name }}</span>
                            <span class="block text-[11px] text-[var(--cc-muted)]">{{ roleLabel }}</span>
                        </span>
                    </button>
                    <template v-if="menuOpen">
                        <button type="button" tabindex="-1" aria-label="Close menu" class="fixed inset-0 z-40 cursor-default" @click="menuOpen = false"></button>
                        <div role="menu" class="cc-card absolute right-0 z-50 mt-2 w-56 overflow-hidden p-1.5 shadow-2xl">
                            <div class="px-3 py-2">
                                <p class="truncate text-sm font-semibold">{{ user?.name }}</p>
                                <p class="truncate text-xs text-[var(--cc-muted)]">{{ user?.email }}</p>
                            </div>
                            <div class="cc-divider my-1"></div>
                            <Link :href="route('profile.edit')" role="menuitem" class="cc-row hover:bg-white/5" @click="menuOpen = false">
                                <UserRound class="h-4 w-4 text-[var(--cc-muted)]" aria-hidden="true" /> Profile
                            </Link>
                            <Link :href="route('logout')" method="post" as="button" role="menuitem" class="cc-row w-full text-left hover:bg-white/5">
                                <LogOut class="h-4 w-4 text-[var(--cc-muted)]" aria-hidden="true" /> Log out
                            </Link>
                        </div>
                    </template>
                </div>
            </div>
        </header>

        <!-- LEFT NAVIGATION: floating rail. Icons below lg, labels on lg, collapsible -->
        <nav aria-label="Main"
             :class="['cc-card fixed bottom-11 left-3 top-[4.75rem] z-30 hidden w-[4.5rem] flex-col overflow-y-auto p-2 md:flex', navWidth]">
            <template v-for="(s, si) in sections" :key="s.label">
                <p v-if="!collapsed" class="cc-label hidden px-3.5 pb-1.5 pt-4 first:pt-2 lg:block">{{ s.label }}</p>
                <div v-if="si > 0" :class="['cc-divider mx-2 my-2', collapsed ? 'block' : 'block lg:hidden']"></div>
                <Link v-for="item in s.items" :key="item.key" :href="item.href" :title="item.label"
                      :aria-current="item.active ? 'page' : undefined"
                      :class="['cc-nav', itemCls]">
                    <component :is="item.icon" class="h-5 w-5 shrink-0" aria-hidden="true" />
                    <span :class="[labelCls, 'truncate']">{{ item.label }}</span>
                    <span v-if="badges[item.key]" :class="[collapsed ? 'hidden' : 'hidden lg:inline-flex', 'cc-badge ml-auto']">{{ badges[item.key] }}</span>
                    <span v-if="badges[item.key]" :class="[collapsed ? '' : 'lg:hidden', 'absolute right-2 top-2 h-2 w-2 rounded-full bg-[var(--cc-crit)]']" aria-hidden="true"></span>
                </Link>
            </template>

            <button type="button" :aria-label="collapsed ? 'Expand sidebar' : 'Collapse sidebar'" :aria-pressed="collapsed" @click="toggleNav"
                    class="cc-nav mt-auto hidden justify-center lg:flex">
                <component :is="collapsed ? ChevronsRight : ChevronsLeft" class="h-5 w-5 shrink-0" aria-hidden="true" />
                <span v-if="!collapsed" class="flex-1 truncate text-left">Collapse</span>
            </button>
        </nav>

        <!-- Mobile bottom navigation -->
        <nav aria-label="Main (mobile)" class="cc-glass fixed inset-x-0 bottom-0 z-30 flex border-t pb-[env(safe-area-inset-bottom)] md:hidden">
            <Link v-for="item in pinnedItems" :key="item.key" :href="item.href"
                  :aria-current="item.active ? 'page' : undefined"
                  :class="['flex flex-1 flex-col items-center gap-0.5 py-2.5 text-[10px] font-semibold', item.active ? 'text-[var(--cc-accent)]' : 'text-[var(--cc-muted)]']">
                <component :is="item.icon" class="h-5 w-5" aria-hidden="true" />
                {{ item.label }}
            </Link>
            <button type="button" class="flex flex-1 flex-col items-center gap-0.5 py-2.5 text-[10px] font-semibold text-[var(--cc-muted)]" @click="openPalette">
                <MoreHorizontal class="h-5 w-5" aria-hidden="true" />
                More
            </button>
        </nav>

        <!-- MAIN WORKSPACE -->
        <main id="cc-main" tabindex="-1"
              :class="['min-h-screen px-3 pb-28 pt-[5.25rem] transition-[padding] duration-200 focus:outline-none sm:px-4 md:pb-16 md:pl-[6.25rem] motion-reduce:transition-none',
                       mainPad, panelOpen ? 'xl:pr-[27.5rem]' : 'xl:pr-6']">
            <div v-if="$slots.header" class="cc-page-header mb-6"><slot name="header" /></div>
            <slot />
        </main>

        <!-- RIGHT CONTEXT PANEL -->
        <slot name="context" />

        <StatusBar :role-label="roleLabel" />

        <!-- COMMAND PALETTE -->
        <div v-if="paletteOpen" class="fixed inset-0 z-50 flex items-start justify-center px-4 pt-[14vh]" role="dialog" aria-modal="true" aria-label="Command palette"
             @keydown.esc.stop="closePalette" @keydown="trap">
            <button type="button" tabindex="-1" aria-label="Close search" class="absolute inset-0 bg-black/60 backdrop-blur-sm" @click="closePalette"></button>
            <div ref="palette" class="cc-card relative w-full max-w-xl overflow-hidden shadow-[0_30px_80px_-20px_rgba(0,0,0,.9)]">
                <div class="flex items-center gap-3 border-b px-4">
                    <Search class="h-4 w-4 text-[var(--cc-muted)]" aria-hidden="true" />
                    <input ref="input" v-model="query" type="text" placeholder="Search pages…" aria-label="Search"
                           class="h-14 flex-1 !border-0 !bg-transparent text-sm !shadow-none focus:!outline-none focus:!ring-0"
                           @input="cursor = 0"
                           @keydown.down.prevent="move(1)" @keydown.up.prevent="move(-1)"
                           @keydown.enter.prevent="go" @keydown.esc.stop="closePalette" />
                    <button type="button" aria-label="Close search" class="flex h-8 w-8 items-center justify-center rounded-lg text-[var(--cc-muted)] hover:bg-white/10" @click="closePalette">
                        <X class="h-4 w-4" aria-hidden="true" />
                    </button>
                </div>

                <ul class="max-h-80 overflow-y-auto p-2" role="listbox">
                    <li v-if="results.length" class="cc-label px-3 pb-1 pt-2" role="presentation">Go to</li>
                    <li v-for="(r, i) in results" :key="r.key" role="option" :aria-selected="i === cursor">
                        <Link :href="r.href" class="cc-row" :aria-selected="i === cursor" @click="paletteOpen = false" @mouseenter="cursor = i">
                            <component :is="r.icon" class="h-4 w-4 text-[var(--cc-muted)]" aria-hidden="true" />
                            <span class="flex-1">{{ r.label }}</span>
                            <CornerDownLeft v-if="i === cursor" class="h-3.5 w-3.5 text-[var(--cc-muted)]" aria-hidden="true" />
                        </Link>
                    </li>
                    <li v-if="!results.length" class="px-3 py-6 text-center text-sm text-[var(--cc-muted)]">No matching pages.</li>

                    <!-- Assistant entry point: visible but honest until the backend exists -->
                    <li v-if="query.trim()" role="presentation" class="mt-1 border-t pt-2">
                        <div class="cc-row opacity-60" aria-disabled="true">
                            <Sparkles class="h-4 w-4 text-[var(--cc-accent)]" aria-hidden="true" />
                            <span class="flex-1 truncate">Ask the assistant: “{{ query.trim() }}”</span>
                            <span class="cc-chip !py-0 !text-[10px]">Soon</span>
                        </div>
                    </li>
                </ul>

                <div class="flex items-center gap-4 border-t px-4 py-2.5 text-[11px] text-[var(--cc-faint)]">
                    <span><kbd class="cc-kbd">↑</kbd> <kbd class="cc-kbd">↓</kbd> move</span>
                    <span><kbd class="cc-kbd">↵</kbd> open</span>
                    <span><kbd class="cc-kbd">Esc</kbd> close</span>
                </div>
            </div>
        </div>
    </div>
</template>