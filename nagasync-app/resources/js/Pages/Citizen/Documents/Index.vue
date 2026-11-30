<script setup>
/**
 * Activity: where a resident tracks every request they have made, laid out like a filing cabinet.
 *   Drawers  = where a request stands (In progress, Ready to claim, Issued, Closed)
 *   Folders  = one per request, shelved newest first under its month
 *   Papers   = inside a folder: the requirements, fee, QR code and certificate
 * Starting a new request opens the same popup as the Services page.
 */
import CabinetDrawers from '@/Components/CabinetDrawers.vue';
import RequestCalendar from '@/Components/RequestCalendar.vue';
import RequestDocumentModal from '@/Components/RequestDocumentModal.vue';
import RequestFolder from '@/Components/RequestFolder.vue';
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { DRAWERS, drawerOf, monthOf, needsAction, requestDate } from '@/utils/cabinet';
import { dayKey, fromKey, marksFrom } from '@/utils/dateKey';
import { useLiveData } from '@/utils/useLiveData';
import { Head } from '@inertiajs/vue3';
import { AlertTriangle, Archive, Plus, Search, X } from 'lucide-vue-next';
import { computed, onMounted, ref } from 'vue';

const props = defineProps({
    // { barangay: [...types], city: [...types] }
    groups: { type: Object, default: () => ({ barangay: [], city: [] }) },
    documents: { type: Array, default: () => [] },
    // { 'Business Permit (New)': [{ id, name, description, is_required, kind, satisfied_by_type, allow_upload_fallback, max_age_days }], ... }
    requirements: { type: Object, default: () => ({}) },
    // { [requirementId]: [{ id, tracking_number, document_type, issued_at }] }  approved docs the resident can reuse
    linkable: { type: Object, default: () => ({}) },
    // { [requirementId]: { id, tracking_number, status } | null }  a matching request already in progress
    inProgress: { type: Object, default: () => ({}) },
    // Types where the business itself is the purpose, so "What is it for?" is skipped
    purposeless: { type: Array, default: () => [] },
    // { [type]: [{ key, label, fee, student }] }  purposes the citizen picks from (empty = free-text purpose)
    purposes: { type: Object, default: () => ({}) },
    // { [type]: [{ key, label, type, required, options }] }  details printed on the certificate
    personalFields: { type: Object, default: () => ({}) },
    // Online payment surcharge in pesos
    convenienceFee: { type: Number, default: 0 },
    // Document type to open the request form on (?type=... from a link elsewhere in the app)
    preselect: { type: String, default: null },
});

// A tracker should not go stale: statuses refresh on their own (and when the tab is shown again)
useLiveData({ only: ['documents'], interval: 30000 });

// ---- What is in the cabinet -------------------------------------------------
const time = (d) => new Date(requestDate(d) ?? 0).getTime() || 0;
const docs = computed(() => [...props.documents].sort((a, b) => time(b) - time(a))); // newest first

// Counts cover every request, so they stay put while the list below is filtered
const drawers = computed(() => DRAWERS.map((d) => {
    const inDrawer = docs.value.filter((x) => drawerOf(x.status) === d.key);
    return { key: d.key, label: d.label, hint: d.hint, count: inDrawer.length, attention: inDrawer.filter(needsAction).length };
}));
const attentionTotal = computed(() => docs.value.filter(needsAction).length);

// ---- Filters ----------------------------------------------------------------
const drawer = ref(null); // drawer key, or null = every drawer
const query = ref('');
const selectedDate = ref(null); // 'YYYY-MM-DD' (local time) from the calendar
const attentionOnly = ref(false);

const needle = computed(() => query.value.trim().toLowerCase());
const filtering = computed(() => !!(drawer.value || needle.value || selectedDate.value || attentionOnly.value));

const shown = computed(() => docs.value.filter((d) => (
    (!drawer.value || drawerOf(d.status) === drawer.value)
    && (!attentionOnly.value || needsAction(d))
    && (!selectedDate.value || dayKey(requestDate(d)) === selectedDate.value)
    && (!needle.value || [d.tracking_number, d.document_type, d.purpose].some((v) => String(v ?? '').toLowerCase().includes(needle.value)))
)));

// Shelve the folders by month, newest first
const months = computed(() => {
    const out = [];
    for (const d of shown.value) {
        const m = monthOf(requestDate(d));
        let group = out.find((g) => g.key === m.key);
        if (!group) {
            group = { ...m, docs: [] };
            out.push(group);
        }
        group.docs.push(d);
    }
    return out;
});

const drawerLabel = computed(() => DRAWERS.find((d) => d.key === drawer.value)?.label ?? '');
const dateLabel = computed(() => (selectedDate.value
    ? fromKey(selectedDate.value).toLocaleDateString('en-PH', { month: 'long', day: 'numeric', year: 'numeric' })
    : ''));

// { 'YYYY-MM-DD': [status, ...] }, used by the calendar for its colored dots
const dateMarks = computed(() => marksFrom(props.documents, requestDate));

function clearFilters() {
    drawer.value = null;
    query.value = '';
    selectedDate.value = null;
    attentionOnly.value = false;
}
function showAttention() {
    clearFilters();
    attentionOnly.value = true;
}

// ---- New request (the same popup as on the Services page) ---------------------
const formData = computed(() => ({
    groups: props.groups,
    requirements: props.requirements,
    linkable: props.linkable,
    inProgress: props.inProgress,
    purposeless: props.purposeless,
    purposes: props.purposes,
    personalFields: props.personalFields,
}));

const modal = ref({ open: false, type: null, resumeFor: null });
const openRequest = (type = null, resumeFor = null) => { modal.value = { open: true, type, resumeFor }; };
const closeRequest = () => { modal.value = { ...modal.value, open: false }; };

// Once sent, show everything so the new folder is easy to find
const onSubmitted = () => clearFilters();

onMounted(() => {
    if (props.preselect) openRequest(props.preselect);
});

const steps = [
    { t: 'Choose', d: 'Barangay or City Hall document.' },
    { t: 'Attach', d: 'Upload requirements or reuse your approved barangay documents.' },
    { t: 'Staff check', d: 'Staff verify your uploads and confirm the fee before approving.' },
    { t: 'Claim', d: 'Free documents are issued on approval. Otherwise show your QR code at the counter and pay.' },
];
</script>

<template>
    <Head title="Activity" />
    <AuthenticatedLayout>
        <template #header>Activity</template>

        <!-- Mobile header: request history calendar (on desktop it sits above the folders) -->
        <template #mobile-extra>
            <RequestCalendar v-model="selectedDate" :marks="dateMarks" />
        </template>

        <div class="mx-auto max-w-4xl space-y-5 p-4 sm:p-6">
            <!-- Find a request, or start one -->
            <div class="flex flex-col gap-3 sm:flex-row sm:items-center">
                <label v-if="docs.length" class="relative block flex-1">
                    <span class="sr-only">Search your requests</span>
                    <Search class="pointer-events-none absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-gray-500" aria-hidden="true" />
                    <input v-model="query" type="search" placeholder="Search by tracking number or document"
                           class="w-full rounded-2xl border-gray-300 py-3 pl-10 text-sm focus:border-[#3D2470] focus:ring-[#3D2470]" />
                </label>
                <button type="button" aria-haspopup="dialog" @click="openRequest()"
                        class="inline-flex items-center justify-center gap-2 rounded-2xl bg-[#F04A2B] px-5 py-3 font-bold text-white shadow transition hover:bg-[#D93C1E] focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#F04A2B] focus-visible:ring-offset-2 sm:ml-auto motion-reduce:transition-none">
                    <Plus class="h-4 w-4" aria-hidden="true" /> Request a document
                </button>
            </div>

            <!-- Something needs the resident -->
            <div v-if="attentionTotal && !attentionOnly" class="flex flex-wrap items-center justify-between gap-3 rounded-2xl bg-orange-50 p-4 text-orange-950 ring-1 ring-orange-200">
                <p class="flex items-center gap-2 text-sm font-semibold">
                    <AlertTriangle class="h-5 w-5 shrink-0 text-[#F04A2B]" aria-hidden="true" />
                    {{ attentionTotal }} {{ attentionTotal === 1 ? 'request needs' : 'requests need' }} your action
                </p>
                <button type="button" @click="showAttention"
                        class="rounded-full bg-[#F04A2B] px-4 py-1.5 text-xs font-bold text-white hover:bg-[#D93C1E] focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#F04A2B] focus-visible:ring-offset-2">
                    Show them
                </button>
            </div>

            <!-- Nothing filed yet -->
            <section v-if="!docs.length" class="rounded-3xl border-2 border-dashed border-[#3D2470]/20 p-8 text-center sm:p-10">
                <Archive class="mx-auto h-9 w-9 text-[#3D2470]/50" aria-hidden="true" />
                <h2 class="mt-3 text-lg font-extrabold text-[#3D2470]">Your cabinet is empty</h2>
                <p class="mx-auto mt-1 max-w-sm text-sm text-gray-600">Every request you make is filed here as a folder, so you can follow it from the first review to the day you claim your document.</p>
                <button type="button" aria-haspopup="dialog" @click="openRequest()"
                        class="mt-5 inline-flex items-center gap-2 rounded-2xl bg-[#3D2470] px-5 py-3 font-bold text-white hover:bg-[#2E1B58] focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#3D2470] focus-visible:ring-offset-2">
                    <Plus class="h-4 w-4" aria-hidden="true" /> Start your first request
                </button>
            </section>

            <template v-else>
                <!-- Drawers -->
                <CabinetDrawers v-model="drawer" :drawers="drawers" :total="docs.length" />

                <!-- Desktop: the calendar lives here (on mobile it is in the header) -->
                <RequestCalendar v-model="selectedDate" :marks="dateMarks" variant="light" class="hidden md:block" />

                <!-- What the list is narrowed to -->
                <div v-if="filtering" class="flex flex-wrap items-center gap-2 rounded-xl bg-[#F1E8F6] px-3 py-2 text-sm text-[#3D2470]">
                    <span>Showing <strong>{{ shown.length }}</strong> of {{ docs.length }}</span>
                    <span v-if="drawer" class="rounded-full bg-white px-2 py-0.5 text-xs font-bold">{{ drawerLabel }}</span>
                    <span v-if="attentionOnly" class="rounded-full bg-white px-2 py-0.5 text-xs font-bold">Needs your action</span>
                    <span v-if="selectedDate" class="rounded-full bg-white px-2 py-0.5 text-xs font-bold">{{ dateLabel }}</span>
                    <span v-if="needle" class="rounded-full bg-white px-2 py-0.5 text-xs font-bold">"{{ query.trim() }}"</span>
                    <button type="button" @click="clearFilters"
                            class="ml-auto inline-flex items-center gap-1 font-bold underline focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#3D2470]">
                        <X class="h-3.5 w-3.5" aria-hidden="true" /> Show all
                    </button>
                </div>

                <!-- Folders, shelved by month -->
                <section v-for="m in months" :key="m.key" :aria-labelledby="`month-${m.key}`" class="space-y-3">
                    <h3 :id="`month-${m.key}`" class="flex items-center gap-2 px-1 text-xs font-bold uppercase tracking-wider text-[#3D2470]/70">
                        {{ m.label }}
                        <span class="rounded-full bg-[#F1E8F6] px-2 py-0.5 text-[10px] tabular-nums text-[#3D2470]">{{ m.docs.length }}</span>
                    </h3>
                    <RequestFolder v-for="d in m.docs" :key="d.id" :doc="d"
                                   :requirements="requirements" :linkable="linkable" :in-progress="inProgress"
                                   :purposeless="purposeless" :convenience-fee="convenienceFee"
                                   :default-open="needsAction(d)"
                                   @request-first="(from, prerequisite) => openRequest(prerequisite, from)" />
                </section>

                <div v-if="!shown.length" role="status" class="rounded-3xl bg-gray-50 p-8 text-center">
                    <p class="font-semibold text-[#3D2470]">No requests match</p>
                    <p class="mt-1 text-sm text-gray-600">Try another drawer, date or search.</p>
                    <button type="button" @click="clearFilters" class="mt-3 text-sm font-bold text-[#3D2470] underline">Show all requests</button>
                </div>
            </template>

            <!-- The four steps, tucked away once the resident knows them -->
            <details class="rounded-3xl bg-[#F1E8F6] p-5">
                <summary class="cursor-pointer text-base font-extrabold text-[#3D2470] focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#3D2470]">How requests work</summary>
                <ol class="mt-4 grid gap-4 sm:grid-cols-4">
                    <li v-for="(s, i) in steps" :key="s.t" class="flex items-start gap-3">
                        <span class="flex h-9 w-9 shrink-0 items-center justify-center rounded-full bg-[#3D2470] text-sm font-bold text-white">{{ i + 1 }}</span>
                        <div>
                            <p class="font-bold text-[#3D2470]">{{ s.t }}</p>
                            <p class="text-sm text-[#1B1340]/70">{{ s.d }}</p>
                        </div>
                    </li>
                </ol>
            </details>
        </div>

        <RequestDocumentModal :open="modal.open" :data="formData" :type="modal.type" :resume-for="modal.resumeFor"
                              :show-track-link="false" @close="closeRequest" @submitted="onSubmitted" />
    </AuthenticatedLayout>
</template>