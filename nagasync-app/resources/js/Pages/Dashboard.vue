<script setup>
import MetricCard from '@/Components/MetricCard.vue';
import { iconFor } from '@/icons';
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link, usePage } from '@inertiajs/vue3';
import { AlertTriangle, ArrowRight, BadgeCheck, CalendarDays, ChevronRight, Info, Landmark, MapPin, Newspaper, Store } from 'lucide-vue-next';
import { computed } from 'vue';

const props = defineProps({
    hero: { type: Object, default: () => ({ title: '', subtitle: '', cta: null }) },
    metrics: { type: Array, default: () => [] },
    // Still sent by DashboardController but no longer shown (Progress and weekly chart were removed).
    // Declared so Inertia does not pass them down as stray attributes.
    gauges: { type: Array, default: () => [] },
    week: { type: Array, default: () => [] },
    rangeLabel: String,
    activityLabel: String,
    // Things the resident should act on: [{ key, title, detail?, href, cta?, tone: 'warn' | 'ok' | 'info' }]
    attention: { type: Array, default: () => [] },
    openPolls: { type: Array, default: () => [] },
    canVote: { type: Boolean, default: false },
    system: { type: Array, default: null },
    // Same items as the Guide page: { title, date?, tag?, image? }. The panel is hidden when empty.
    news: { type: Array, default: () => [] },
});

// ---- Role + services ----------------------------------------------------------------------
// Visibility is cosmetic; the route middleware is the real access control (see routes/web.php)
const allServices = [
    { title: 'Request Documents', sub: 'Request and track', href: route('services.index', {}, false), icon: 'file', primary: true, roles: ['citizen', 'barangay_staff', 'admin'] },
    { title: 'Payments', sub: 'Pay municipal fees', href: route('payments.index', {}, false), icon: 'wallet', roles: ['barangay_staff', 'admin'] },
    { title: 'Emergency', sub: 'Hold to send an alert', href: route('emergency.index', {}, false), icon: 'siren', roles: ['barangay_staff', 'admin'] },
    { title: 'Market Prices', sub: 'Today\'s prices', href: route('market.index', {}, false), icon: 'store', roles: ['citizen', 'admin'] },
    { title: 'Community Polls', sub: 'Have your say', href: route('polls.index', {}, false), icon: 'vote', roles: ['citizen', 'admin'] },
    { title: 'Explore Market', sub: 'Local businesses', href: route('explore.index', {}, false), icon: 'compass', roles: ['citizen', 'barangay_staff', 'admin'] },
    { title: 'Document Queues', sub: 'Review incoming requests', href: route('staff.documents.index', {}, false), icon: 'list', roles: ['barangay_staff', 'admin'] },
];

const ROLE_LABELS = {
    citizen: 'Citizen', barangay_staff: 'Barangay Staff', city_staff: 'City Hall Staff',
    treasury: 'Treasury Office', mdrrmo: 'MDRRMO Responder', admin: 'Administrator',
};

const role = computed(() => usePage().props.auth.user?.role);
const roleLabel = computed(() => ROLE_LABELS[role.value] ?? 'Account');
const services = computed(() => allServices.filter((s) => s.roles.includes(role.value)));

// Mobile citizen view: the hub shows only Request Documents, Guide and News.
// Other roles, and tablet/desktop, keep the full list above.
const guideService = { title: 'Guide', sub: 'News and how-to', href: route('guide.index', {}, false), icon: 'clipboard' };
const newsService = { title: 'News', sub: 'City updates', href: route('news.index', {}, false), icon: 'newspaper' };
const isCitizen = computed(() => role.value === 'citizen');
const mobileServices = computed(() => (isCitizen.value
    ? [allServices.find((s) => s.title === 'Request Documents'), guideService, newsService].filter(Boolean)
    : services.value));
const canSeePolls = computed(() => ['citizen', 'admin'].includes(role.value));

// The controller sends the same cards to everyone. Drop the ones that link to a module this role
// cannot open (they would 403): path prefix -> roles allowed. Keep in sync with routes/web.php.
const MODULE_ROLES = {
    '/payments': ['barangay_staff', 'admin'],
    '/emergency': ['barangay_staff', 'admin'],
    '/polls': ['citizen', 'admin'],
    '/market': ['citizen', 'admin'],
    '/documents': ['citizen', 'barangay_staff', 'admin'],
};
const canOpen = (href) => {
    let path = '';
    try { path = new URL(href ?? '', window.location.origin).pathname; } catch { return true; }
    const hit = Object.entries(MODULE_ROLES).find(([prefix]) => path.startsWith(prefix));
    return !hit || hit[1].includes(role.value);
};
const visibleMetrics = computed(() => props.metrics.filter((m) => canOpen(m.href)));

// ---- Needs your attention -----------------------------------------------------------------
// Server items (requests sent back, documents ready to claim) first, then any poll open for a vote.
const ATTENTION_STYLE = {
    warn: { bar: 'border-l-ns-coral', chip: 'bg-ns-coral/15 text-ns-coral', icon: AlertTriangle },
    ok: { bar: 'border-l-ns-teal', chip: 'bg-ns-teal/25 text-ns-ink', icon: BadgeCheck },
    info: { bar: 'border-l-ns-violet', chip: 'bg-ns-violet/15 text-ns-violet', icon: Info },
};
const attentionStyle = (a) => ATTENTION_STYLE[a.tone] ?? ATTENTION_STYLE.info;

const attentionItems = computed(() => {
    const polls = canSeePolls.value
        ? props.openPolls.slice(0, 3).map((p) => ({
            key: `poll-${p.id}`,
            tone: 'info',
            title: p.title,
            detail: props.canVote
                ? `Poll closes ${p.closes_at}`
                : `Poll closes ${p.closes_at}. Your barangay must verify you as a resident before you can vote.`,
            href: route('polls.index', {}, false),
            cta: props.canVote ? 'Vote' : 'View',
        }))
        : [];
    return [...props.attention, ...polls].filter((a) => canOpen(a.href));
});

// ---- Header + news ------------------------------------------------------------------------
// Photos live in public/images/naga/. The header photo follows the role, so each office feels like its own space.
const ROLE_PHOTOS = {
    citizen: '/images/naga/plaza-monument.webp',
    barangay_staff: '/images/naga/city-hall.webp',
    city_staff: '/images/naga/city-hall.webp',
    treasury: '/images/naga/city-hall.webp',
    mdrrmo: '/images/naga/rotonda.webp',
    admin: '/images/naga/porta-mariae.webp',
};
const heroPhoto = computed(() => ROLE_PHOTOS[role.value] ?? '/images/naga/porta-mariae.webp');
const today = new Date().toLocaleDateString('en-PH', { weekday: 'long', month: 'long', day: 'numeric' });

// Latest news panel: the three newest stories, each with a thumbnail
const NEWS_FALLBACKS = ['/images/naga/plaza-monument.webp', '/images/naga/city-hall.webp', '/images/naga/rotonda.webp'];
const latestNews = computed(() => props.news.slice(0, 3).map((n, i) => ({
    ...n,
    img: n.image ?? NEWS_FALLBACKS[i % NEWS_FALLBACKS.length],
    focus: n.focus ?? 'center',
})));
const NEWS_TAGS = { 'City news': 'bg-ns-orange text-ns-ink', Economy: 'bg-ns-teal text-ns-ink', Technology: 'bg-ns-violet text-white', Explainer: 'bg-ns-mist text-ns-navy' };
const newsTag = (t) => NEWS_TAGS[t] ?? 'bg-ns-navy text-white';

const panel = 'rounded-2xl border border-ns-mist bg-white shadow-card';
const focusRing = 'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ns-violet';
</script>

<template>
    <Head title="Dashboard" />

    <AuthenticatedLayout grid>
        <template #header>Dashboard</template>

        <!-- Main column: what to do first, then the numbers -->
        <div class="col-span-12 flex flex-col gap-6 lg:col-span-8">
            <!-- 1. Where you stand. Tablet / desktop: the city photo header -->
            <section class="relative isolate hidden overflow-hidden rounded-2xl bg-ns-navy p-6 text-white shadow-card md:block lg:p-8" aria-label="Welcome">
                <img :src="heroPhoto" alt="" aria-hidden="true" fetchpriority="high"
                     class="absolute inset-0 -z-20 h-full w-full object-cover object-center" />
                <div class="absolute inset-0 -z-10 bg-gradient-to-r from-ns-navy via-ns-navy/85 to-ns-navy/30" aria-hidden="true"></div>
                <div class="absolute inset-0 -z-10 bg-gradient-to-t from-ns-navy/70 via-transparent to-transparent" aria-hidden="true"></div>

                <div class="relative flex items-start gap-4">
                    <span class="flex h-12 w-12 shrink-0 items-center justify-center rounded-xl bg-white/15 ring-1 ring-white/30 backdrop-blur">
                        <Landmark class="h-6 w-6 text-ns-orange" aria-hidden="true" />
                    </span>
                    <div class="min-w-0 flex-1">
                        <div class="flex flex-wrap items-center gap-2 text-xs font-semibold uppercase tracking-widest">
                            <span class="inline-flex items-center gap-1.5 rounded-full border border-white/25 bg-white/10 px-2.5 py-1 text-white/90 backdrop-blur">
                                <MapPin class="h-3 w-3 text-ns-orange" aria-hidden="true" /> {{ roleLabel }} · City of Naga
                            </span>
                            <span class="inline-flex items-center gap-1.5 text-white/75">
                                <CalendarDays class="h-3 w-3" aria-hidden="true" /> {{ today }}
                            </span>
                        </div>
                        <h2 class="mt-3 text-2xl font-extrabold leading-tight lg:text-3xl">{{ hero.title }}</h2>
                        <p class="mt-1 max-w-xl text-base text-white/85">{{ hero.subtitle }}</p>
                        <div class="mt-5 flex flex-wrap items-center gap-3">
                            <Link v-if="hero.cta" :href="hero.cta.href"
                                  class="inline-flex h-11 items-center gap-2 rounded-xl bg-ns-orange px-5 text-sm font-bold text-ns-ink shadow-card transition hover:brightness-105 active:scale-95 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white">
                                {{ hero.cta.label }} <ArrowRight class="h-4 w-4" aria-hidden="true" />
                            </Link>
                            <Link v-if="isCitizen" :href="route('documents.index')"
                                  class="inline-flex h-11 items-center rounded-xl border border-white/30 bg-white/10 px-4 text-sm font-semibold text-white backdrop-blur transition hover:bg-white/20 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white">
                                Track my requests
                            </Link>
                        </div>
                    </div>
                </div>
                <div class="absolute inset-x-0 bottom-0 flex h-1" aria-hidden="true">
                    <span class="flex-1 bg-ns-orange"></span><span class="flex-1 bg-ns-teal"></span><span class="flex-1 bg-ns-violet"></span>
                </div>
            </section>

            <!-- Phone: the layout already greets you with a photo banner, so this is just the next step -->
            <section v-if="hero.subtitle || hero.cta" class="relative overflow-hidden rounded-2xl bg-ns-navy p-4 pb-5 text-white shadow-card md:hidden" aria-label="Next step">
                <p class="flex items-center gap-1.5 text-xs font-semibold uppercase tracking-widest text-white/75">
                    <CalendarDays class="h-3.5 w-3.5 text-ns-orange" aria-hidden="true" /> {{ today }}
                </p>
                <h2 v-if="hero.subtitle" class="mt-2 text-base font-bold leading-snug">{{ hero.subtitle }}</h2>

                <!-- One clear primary action; residents also get a quiet link to their requests -->
                <Link v-if="hero.cta" :href="hero.cta.href"
                      class="mt-4 flex h-12 w-full items-center justify-center gap-2 rounded-xl bg-ns-orange px-5 text-sm font-bold text-ns-ink transition active:scale-[0.98] focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white">
                    {{ hero.cta.label }} <ArrowRight class="h-4 w-4" aria-hidden="true" />
                </Link>
                <Link v-if="isCitizen" :href="route('documents.index')"
                      class="mt-1 flex h-11 w-full items-center justify-center rounded-xl text-sm font-semibold text-white/90 underline-offset-4 hover:underline focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white">
                    Track my requests
                </Link>

                <div class="absolute inset-x-0 bottom-0 flex h-1" aria-hidden="true">
                    <span class="flex-1 bg-ns-orange"></span><span class="flex-1 bg-ns-teal"></span><span class="flex-1 bg-ns-violet"></span>
                </div>
            </section>

            <!-- 2. Needs your attention: only shown when there is something to do -->
            <section v-if="attentionItems.length" aria-label="Needs your attention">
                <h3 class="mb-2 flex items-center gap-2 text-base font-bold">
                    Needs your attention
                    <span class="rounded-full bg-ns-coral px-2 py-0.5 text-xs font-bold text-white">{{ attentionItems.length }}</span>
                </h3>
                <ul class="space-y-2">
                    <li v-for="a in attentionItems" :key="a.key">
                        <Link :href="a.href" :class="[panel, 'flex items-center gap-3 border-l-4 p-4 transition hover:shadow-md active:scale-[0.99]', attentionStyle(a).bar, focusRing]">
                            <span :class="['flex h-10 w-10 shrink-0 items-center justify-center rounded-xl', attentionStyle(a).chip]">
                                <component :is="attentionStyle(a).icon" class="h-5 w-5" aria-hidden="true" />
                            </span>
                            <span class="min-w-0 flex-1">
                                <span class="block text-sm font-bold leading-snug">{{ a.title }}</span>
                                <span v-if="a.detail" class="mt-0.5 block text-xs text-slate-600">{{ a.detail }}</span>
                            </span>
                            <span class="shrink-0 text-sm font-semibold text-ns-violet">{{ a.cta ?? 'Open' }}</span>
                            <ChevronRight class="h-4 w-4 shrink-0 opacity-40" aria-hidden="true" />
                        </Link>
                    </li>
                </ul>
            </section>

            <!-- 3. Services: every office reachable from one place -->
            <section v-if="services.length" :class="[panel, 'p-4 md:p-5']" aria-label="Services">
                <div class="mb-3 flex items-baseline justify-between">
                    <h3 class="text-base font-bold">What would you like to do?</h3>
                    <span class="hidden text-xs text-slate-600 md:inline">{{ services.length }} services for you</span>
                    <Link :href="route('services.index')" class="text-sm font-semibold text-ns-violet md:hidden">See all ›</Link>
                </div>

                <!-- Mobile: icon tiles -->
                <div :class="['grid gap-2 md:hidden', isCitizen ? 'grid-cols-3' : 'grid-cols-4']">
                    <Link v-for="s in mobileServices" :key="s.href" :href="s.href"
                          :class="['flex flex-col items-center gap-1.5 rounded-xl border border-ns-mist p-2 text-center transition active:scale-95', focusRing]">
                        <span :class="['flex h-11 w-11 items-center justify-center rounded-xl', s.primary ? 'bg-ns-orange text-ns-ink' : 'bg-ns-mist text-ns-navy']">
                            <component :is="iconFor(s.icon)" class="h-5 w-5" aria-hidden="true" />
                        </span>
                        <span class="text-xs font-semibold leading-tight">{{ s.title }}</span>
                    </Link>
                </div>

                <!-- Tablet / desktop: rows -->
                <div class="hidden gap-3 md:grid md:grid-cols-2 xl:grid-cols-3">
                    <Link v-for="s in services" :key="s.href" :href="s.href"
                          :class="['group flex items-center gap-3 rounded-xl border border-ns-mist p-3 transition hover:border-ns-violet/40 hover:shadow-md active:scale-[0.98]', focusRing]">
                        <span :class="['flex h-11 w-11 shrink-0 items-center justify-center rounded-lg', s.primary ? 'bg-ns-orange text-ns-ink' : 'bg-ns-mist text-ns-navy']">
                            <component :is="iconFor(s.icon)" class="h-5 w-5" aria-hidden="true" />
                        </span>
                        <span class="min-w-0 flex-1">
                            <span class="block truncate text-sm font-semibold">{{ s.title }}</span>
                            <span class="block truncate text-xs text-slate-600">{{ s.sub }}</span>
                        </span>
                        <ChevronRight class="h-4 w-4 opacity-40 transition group-hover:translate-x-0.5 group-hover:opacity-80" aria-hidden="true" />
                    </Link>
                </div>
            </section>

            <!-- 4. At a glance: the numbers, under one heading -->
            <section v-if="visibleMetrics.length" aria-label="Key figures">
                <h3 class="mb-2 text-base font-bold">At a glance</h3>
                <div class="grid grid-cols-2 gap-4 xl:grid-cols-4">
                    <MetricCard v-for="m in visibleMetrics" :key="m.label" :metric="m" />
                </div>
            </section>
        </div>

        <!-- Side column: city information -->
        <aside class="col-span-12 space-y-6 lg:col-span-4">
            <!-- Latest news -->
            <section v-if="latestNews.length" :class="[panel, 'overflow-hidden']" aria-label="Latest news">
                <div class="flex items-center justify-between gap-2 px-5 pb-2 pt-4">
                    <h3 class="flex items-center gap-2 text-base font-bold">
                        <Newspaper class="h-4 w-4 text-ns-violet" aria-hidden="true" /> Latest news
                    </h3>
                    <Link :href="route('news.index')" class="text-sm font-semibold text-ns-violet hover:underline">See all ›</Link>
                </div>
                <ul class="divide-y divide-ns-mist">
                    <li v-for="n in latestNews" :key="n.title">
                        <Link :href="route('news.index')"
                              :class="['group flex items-center gap-3 px-5 py-3 transition hover:bg-ns-mist/50 focus-visible:ring-inset', focusRing]">
                            <span class="h-16 w-16 shrink-0 overflow-hidden rounded-xl bg-ns-mist">
                                <img :src="n.img" :style="{ objectPosition: n.focus }" alt="" aria-hidden="true" loading="lazy"
                                     class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-110 motion-reduce:transition-none" />
                            </span>
                            <span class="min-w-0 flex-1">
                                <span class="flex flex-wrap items-center gap-x-2 gap-y-0.5">
                                    <span :class="['rounded-full px-2 py-0.5 text-[10px] font-bold uppercase tracking-wide', newsTag(n.tag)]">{{ n.tag ?? 'Update' }}</span>
                                    <span v-if="n.date" class="text-xs text-slate-600">{{ n.date }}</span>
                                </span>
                                <span class="mt-1 line-clamp-2 block text-sm font-semibold leading-snug">{{ n.title }}</span>
                            </span>
                            <ChevronRight class="h-4 w-4 shrink-0 opacity-40 transition group-hover:translate-x-0.5 group-hover:opacity-80" aria-hidden="true" />
                        </Link>
                    </li>
                </ul>
            </section>

            <!-- City spotlight: desktop only, so phones do not scroll past a photo to reach the footer -->
            <section :class="[panel, 'hidden overflow-hidden lg:block']" aria-label="Around Naga">
                <div class="relative isolate h-36">
                    <img src="/images/naga/plaza-monument.webp" alt="Naga plaza monument lit up at night" loading="lazy"
                         class="absolute inset-0 -z-10 h-full w-full object-cover" />
                    <div class="absolute inset-0 -z-10 bg-gradient-to-t from-ns-navy/90 via-ns-navy/20 to-transparent" aria-hidden="true"></div>
                    <div class="absolute inset-x-0 bottom-0 p-4 text-white">
                        <p class="text-xs font-semibold uppercase tracking-widest text-ns-orange">Around Naga</p>
                        <h3 class="text-base font-bold leading-tight">Pilgrim City, lit up at night</h3>
                    </div>
                </div>
                <div class="flex items-center justify-between gap-3 p-4">
                    <p class="text-sm text-slate-600">Support your neighbors and browse local shops.</p>
                    <Link :href="route('explore.index')"
                          :class="['inline-flex shrink-0 items-center gap-1.5 rounded-xl bg-ns-navy px-3.5 py-2 text-sm font-semibold text-white transition hover:bg-ns-ink active:scale-95', focusRing]">
                        <Store class="h-4 w-4" aria-hidden="true" /> Explore
                    </Link>
                </div>
            </section>

            <section v-if="system" :class="[panel, 'p-5']" aria-label="System status">
                <h3 class="mb-3 text-base font-bold">System status</h3>
                <ul class="divide-y text-sm">
                    <li v-for="s in system" :key="s.label" class="flex items-center justify-between gap-2 py-2">
                        <span class="flex items-center gap-2">
                            <span :class="['h-2.5 w-2.5 rounded-full', s.ok ? 'bg-emerald-500' : 'bg-ns-coral']" aria-hidden="true"></span>
                            {{ s.label }}
                        </span>
                        <span class="text-xs text-slate-600">{{ s.ok ? s.detail : 'Check: ' + s.detail }}</span>
                    </li>
                </ul>
            </section>
        </aside>
    </AuthenticatedLayout>
</template>