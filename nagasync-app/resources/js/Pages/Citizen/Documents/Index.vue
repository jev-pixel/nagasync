<script setup>
import CabinetDrawers from '@/Components/CabinetDrawers.vue';
import RequestFolder from '@/Components/RequestFolder.vue';
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { DRAWERS, drawerOf, monthOf, needsAction, requestDate } from '@/utils/cabinet';
import { Head } from '@inertiajs/vue3';
import { AlertTriangle, BadgeCheck, Hourglass, Search, X } from 'lucide-vue-next';
import { computed, ref } from 'vue';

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
    // Document type to open the form on (?type=... from a link elsewhere in the app)
    preselect: { type: String, default: null },
});

// ---- The request form (shared with the popup on the Services page) ------------------------
const formRef = ref(null);
const justSubmitted = ref(false);
const submittedFor = ref(null); // city type to come back to after a prerequisite was requested

const formData = computed(() => ({
    groups: props.groups,
    requirements: props.requirements,
    linkable: props.linkable,
    inProgress: props.inProgress,
    purposeless: props.purposeless,
    purposes: props.purposes,
    personalFields: props.personalFields,
}));

function scrollToForm() {
    document.getElementById('new-request')?.scrollIntoView({ behavior: 'smooth', block: 'start' });
}

// "Request it now" inside a folder's papers: jump the form to the prerequisite
function requestNow(fromType, prerequisiteType) {
    formRef.value?.requestNow(fromType, prerequisiteType);
    scrollToForm();
}

function onSubmitted({ resumeFor }) {
    submittedFor.value = resumeFor;
    drawer.value = null; // make sure the new folder is visible
    query.value = '';
    justSubmitted.value = true;
    setTimeout(() => (justSubmitted.value = false), 10000);
}

// ---- The cabinet --------------------------------------------------------------------------
const drawer = ref(null); // drawer key, or null = every drawer
const query = ref('');

// Counts always cover every request, so they do not jump around while filtering
const drawers = computed(() => DRAWERS.map((d) => {
    const inDrawer = props.documents.filter((x) => drawerOf(x.status) === d.key);
    return {
        key: d.key,
        label: d.label,
        hint: d.hint,
        count: inDrawer.length,
        attention: inDrawer.filter(needsAction).length,
    };
}));
const drawerLabel = computed(() => DRAWERS.find((d) => d.key === drawer.value)?.label ?? '');
const attentionTotal = computed(() => props.documents.filter(needsAction).length);

const shown = computed(() => {
    const q = query.value.trim().toLowerCase();
    return props.documents.filter((d) => {
        if (drawer.value && drawerOf(d.status) !== drawer.value) return false;
        if (!q) return true;
        return [d.document_type, d.tracking_number, d.purpose, d.level === 'city' ? 'city hall' : 'barangay']
            .some((v) => String(v ?? '').toLowerCase().includes(q));
    });
});

// Folders are filed by month, newest first (the server already sends them newest first)
const months = computed(() => {
    const groups = [];
    for (const d of shown.value) {
        const m = monthOf(requestDate(d));
        let g = groups[groups.length - 1];
        if (!g || g.key !== m.key) {
            g = { ...m, docs: [] };
            groups.push(g);
        }
        g.docs.push(d);
    }
    return groups;
});

const filtering = computed(() => Boolean(drawer.value || query.value.trim()));
function clearFilters() {
    drawer.value = null;
    query.value = '';
}
</script>

<template>
    <Head title="Activity" />
    <AuthenticatedLayout>
        <template #header><h2 class="text-lg font-semibold text-white md:text-xl md:text-gray-800">Activity</h2></template>

        <div class="mx-auto max-w-4xl space-y-6 p-4 sm:p-6">
            <!-- Title + the one primary action -->
            <div class="flex flex-wrap items-end justify-between gap-3">
                <div>
                    <h3 class="text-xl font-extrabold text-[#3D2470]">My requests</h3>
                    <p class="text-sm text-gray-600">Every request is a folder. Open a drawer to find it, open a folder to follow it.</p>
                </div>
                <!-- <button type="button" @click="scrollToForm"
                        class="inline-flex items-center gap-2 rounded-xl bg-[#F04A2B] px-4 py-2.5 text-sm font-bold text-white shadow-sm hover:bg-[#D93C1E] focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#F04A2B] focus-visible:ring-offset-2">
                    <Plus class="h-4 w-4" aria-hidden="true" /> New request
                </button> -->
            </div>

            <!-- Success message -->
            <div v-if="justSubmitted" role="status" class="flex items-start gap-3 rounded-2xl bg-emerald-50 p-4 text-emerald-800 ring-1 ring-emerald-200">
                <BadgeCheck class="mt-0.5 h-5 w-5 shrink-0" aria-hidden="true" />
                <div>
                    <p class="font-bold">Request submitted!</p>
                    <p class="text-sm">Staff will check your documents. Follow the progress in the folder below and keep your tracking number.</p>
                    <p v-if="submittedFor" class="mt-1 text-sm font-semibold">
                        Once it is approved, go to City Hall documents and continue your {{ submittedFor }}.
                    </p>
                </div>
            </div>

            <!-- Empty cabinet -->
            <div v-if="!documents.length" class="rounded-3xl border-2 border-dashed border-[#3D2470]/20 p-10 text-center">
                <Hourglass class="mx-auto h-8 w-8 text-[#3D2470]/50" aria-hidden="true" />
                <p class="mt-3 font-semibold text-[#3D2470]">Your cabinet is empty</p>
                <p class="text-sm text-gray-600">Once you submit a request below, it is filed here as a folder you can follow.</p>
            </div>

            <template v-else>
                <!-- Something needs the resident -->
                <button v-if="attentionTotal && drawer !== 'active'" type="button" @click="drawer = 'active'"
                        class="flex w-full items-center gap-3 rounded-2xl bg-[#FFF1E8] p-3 text-left text-sm text-[#7A2E0E] ring-1 ring-[#F5C4AA] hover:bg-[#FDE7D8] focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#F04A2B]">
                    <AlertTriangle class="h-5 w-5 shrink-0 text-[#F04A2B]" aria-hidden="true" />
                    <span><strong>{{ attentionTotal }}</strong> {{ attentionTotal === 1 ? 'request needs' : 'requests need' }} your action. Tap to see {{ attentionTotal === 1 ? 'it' : 'them' }}.</span>
                </button>

                <CabinetDrawers v-model="drawer" :drawers="drawers" :total="documents.length" />

                <!-- Search -->
                <div class="relative">
                    <label for="cabinet-search" class="sr-only">Search your requests</label>
                    <Search class="pointer-events-none absolute left-3.5 top-1/2 h-4 w-4 -translate-y-1/2 text-gray-500" aria-hidden="true" />
                    <input id="cabinet-search" v-model="query" type="search" placeholder="Search by document, purpose or tracking number"
                           class="w-full rounded-xl border-0 bg-white py-2.5 pl-10 pr-10 text-sm text-[#1B1340] shadow-sm ring-1 ring-gray-200 placeholder:text-gray-500 focus:ring-2 focus:ring-[#3D2470]" />
                    <button v-if="query" type="button" @click="query = ''" aria-label="Clear search"
                            class="absolute right-2 top-1/2 -translate-y-1/2 rounded-full p-1.5 text-gray-500 hover:bg-gray-100">
                        <X class="h-4 w-4" aria-hidden="true" />
                    </button>
                </div>

                <!-- What is being shown -->
                <div v-if="filtering" class="flex items-center justify-between gap-2 rounded-xl bg-[#F1E8F6] px-3 py-2 text-sm text-[#3D2470]" role="status">
                    <span>
                        Showing <strong>{{ shown.length }}</strong> {{ shown.length === 1 ? 'folder' : 'folders' }}
                        <template v-if="drawer"> in <strong>{{ drawerLabel }}</strong></template>
                        <template v-if="query.trim()"> matching "<strong>{{ query.trim() }}</strong>"</template>
                    </span>
                    <button type="button" @click="clearFilters" class="shrink-0 font-bold underline">Show all</button>
                </div>

                <p v-if="!shown.length" class="rounded-2xl bg-gray-50 p-6 text-center text-sm text-gray-600">
                    No folders match. Try another drawer or search.
                </p>

                <!-- Folders, filed by month -->
                <section v-for="m in months" :key="m.key" :aria-label="m.label">
                    <h4 class="mb-2 flex items-center gap-3 text-xs font-bold uppercase tracking-wide text-[#3D2470]/70">
                        <span>{{ m.label }}</span>
                        <span class="h-px flex-1 bg-[#3D2470]/15" aria-hidden="true"></span>
                        <span class="font-semibold normal-case tracking-normal text-gray-500">{{ m.docs.length }}</span>
                    </h4>
                    <div class="space-y-3">
                        <RequestFolder v-for="d in m.docs" :key="d.id" :doc="d"
                                       :requirements="requirements" :linkable="linkable" :in-progress="inProgress"
                                       :purposeless="purposeless" :convenience-fee="convenienceFee"
                                       :default-open="needsAction(d)" @request-first="requestNow" />
                    </div>
                </section>
            </template>

            <!-- <section id="new-request" class="scroll-mt-4 space-y-5 pt-2">
                <div class="rounded-3xl bg-[#F1E8F6] p-5 sm:p-6">
                    <h3 class="text-lg font-extrabold text-[#3D2470]">How to request a document</h3>
                    <ol class="mt-4 grid gap-4 sm:grid-cols-4">
                        <li v-for="(s, i) in [
                            { t: 'Choose', d: 'Barangay or City Hall document.' },
                            { t: 'Attach', d: 'Upload requirements or reuse your approved barangay documents.' },
                            { t: 'Staff check', d: 'Staff verify your uploads and confirm the fee before approving.' },
                            { t: 'Claim', d: 'Free documents are issued on approval. Otherwise show your QR code at the counter and pay.' },
                        ]" :key="s.t" class="flex items-start gap-3">
                            <span class="flex h-9 w-9 shrink-0 items-center justify-center rounded-full bg-[#3D2470] text-sm font-bold text-white">{{ i + 1 }}</span>
                            <div>
                                <p class="font-bold text-[#3D2470]">{{ s.t }}</p>
                                <p class="text-sm text-[#1B1340]/70">{{ s.d }}</p>
                            </div>
                        </li>
                    </ol>
                </div>

                <RequestDocumentForm ref="formRef" :data="formData" :initial-type="preselect" @submitted="onSubmitted" />
            </section> -->
        </div>
    </AuthenticatedLayout>
</template>