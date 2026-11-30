<script setup>
/**
 * One request, shown as a folder in the cabinet. Closed, it shows what matters at a glance (what, when,
 * where it stands). Open it to see the papers inside: the requirement checklist, fee, QR code and
 * the certificate. Uploading, linking and paying all happen here, on the request itself.
 */
import CameraCapture from '@/Components/CameraCapture.vue';
import { drawerOf, fmtDate, needsAction } from '@/utils/cabinet';
import { bringFor, checkFile, isCamera, isIssued } from '@/utils/documentForm';
import { router } from '@inertiajs/vue3';
import {
    AlertTriangle, BadgeCheck, Building2, Check, ChevronDown, CreditCard, Download, FileText,
    Landmark, Link2, Paperclip, QrCode, Send, Upload, XCircle,
} from 'lucide-vue-next';
import { computed, ref } from 'vue';

const props = defineProps({
    doc: { type: Object, required: true },
    requirements: { type: Object, default: () => ({}) }, // all requirements, keyed by document type
    linkable: { type: Object, default: () => ({}) },
    inProgress: { type: Object, default: () => ({}) },
    purposeless: { type: Array, default: () => [] },
    convenienceFee: { type: Number, default: 0 },
    defaultOpen: { type: Boolean, default: false },
});
const emit = defineEmits(['request-first']); // (fromType, prerequisiteType)

const open = ref(props.defaultOpen);
const panelId = computed(() => `folder-${props.doc.id}`);
const isCity = computed(() => props.doc.level === 'city');
const drawer = computed(() => drawerOf(props.doc.status));
const attention = computed(() => needsAction(props.doc));

// Manila for work in progress, warm for "come and get it", green once valid, grey when closed.
// The tab shares the folder's colour so the two read as one piece of card.
const TONES = {
    active: { shell: 'border-[#E8D58F] bg-[#FFF7DE]', tab: 'border-[#E8D58F] bg-[#FFF7DE] text-[#5C4600]', rule: 'border-[#E8D58F]', icon: 'bg-[#F7E8B4] text-[#5C4600]' },
    ready: { shell: 'border-[#F5C4AA] bg-[#FFF1E8]', tab: 'border-[#F5C4AA] bg-[#FFF1E8] text-[#7A2E0E]', rule: 'border-[#F5C4AA]', icon: 'bg-[#FBD6C0] text-[#7A2E0E]' },
    issued: { shell: 'border-[#B9E2C7] bg-[#ECF8F0]', tab: 'border-[#B9E2C7] bg-[#ECF8F0] text-[#14532D]', rule: 'border-[#B9E2C7]', icon: 'bg-[#CDEBD8] text-[#14532D]' },
    closed: { shell: 'border-slate-200 bg-slate-100', tab: 'border-slate-200 bg-slate-100 text-slate-700', rule: 'border-slate-300', icon: 'bg-slate-200 text-slate-700' },
};
const tone = computed(() => TONES[drawer.value]);

// ---- Where it stands ---------------------------------------------------------
const stages = [
    { key: 'pending', label: 'Received' },
    { key: 'processing', label: 'Being reviewed' },
    { key: 'approved', label: 'Approved' },
    { key: 'released', label: 'Issued' },
];
const stageIndex = (s) => {
    if (s === 'needs_resubmission') return 1;
    if (s === 'released') return 3;
    return Math.max(0, stages.findIndex((x) => x.key === s));
};
const showTracker = computed(() => ['pending', 'processing', 'needs_resubmission', 'approved', 'released'].includes(props.doc.status));
const current = computed(() => stageIndex(props.doc.status));
const stageChecked = (i) => i < current.value || (props.doc.status === 'released' && i === 3);

// Dates we really know. An approval date is only known while it is "approved", or for barangay documents
// (a City Hall release overwrites issued_at), so a stage with no known date simply shows no date.
const stageDate = (i) => {
    const d = props.doc;
    if (i === 0) return fmtDate(d.created_at);
    if (i === 2 && (d.status === 'approved' || (d.status === 'released' && !isCity.value))) return fmtDate(d.issued_at);
    if (i === 3) return fmtDate(d.released_at);
    return '';
};

const statusInfo = {
    pending: { tone: 'bg-amber-100 text-amber-900', text: 'We received your request and documents. Staff will review them soon.' },
    processing: { tone: 'bg-sky-100 text-sky-900', text: 'Staff are checking your documents now.' },
    needs_resubmission: { tone: 'bg-orange-100 text-orange-900', text: 'Staff need you to update one or more documents. See the papers below.' },
    approved: { tone: 'bg-emerald-100 text-emerald-900', text: '' },
    released: { tone: 'bg-emerald-100 text-emerald-900', text: 'Issued. This document is now valid and can be verified by its QR code.' },
    rejected: { tone: 'bg-red-100 text-red-900', text: 'This request was not approved. See the remarks below, then submit a new one.' },
    revoked: { tone: 'bg-gray-200 text-gray-800', text: 'This document is no longer valid.' },
};
const statusText = computed(() => {
    if (props.doc.status === 'approved') {
        const where = isCity.value ? 'City Hall' : 'your barangay hall';
        return `Approved! Go to ${where}, show your QR code, pay the fee shown below and claim your document. Your requirements are already checked.`;
    }
    return statusInfo[props.doc.status]?.text ?? '';
});
// Words a resident would use (the tracker below says the same things)
const STATUS_LABEL = {
    pending: 'Received', processing: 'Being reviewed', needs_resubmission: 'Needs your update',
    approved: 'Approved', released: 'Issued', rejected: 'Not approved', revoked: 'Revoked',
};
const label = (s) => STATUS_LABEL[s] ?? String(s ?? '').replace(/_/g, ' ');

const peso = (n) => new Intl.NumberFormat('en-PH', { style: 'currency', currency: 'PHP' }).format(Number(n ?? 0));
const canDownload = computed(() => props.doc.status === 'released' && props.doc.level === 'barangay');

// ---- The papers inside -------------------------------------------------------
const attachmentStyle = {
    pending: 'bg-amber-100 text-amber-900',
    verified: 'bg-emerald-100 text-emerald-900',
    rejected: 'bg-red-100 text-red-900',
};

// Pair each requirement of this document type with what the resident provided for it
const items = computed(() => {
    const byReq = Object.fromEntries((props.doc.attachments ?? []).map((a) => [a.document_requirement_id, a]));
    return (props.requirements?.[props.doc.document_type] ?? []).map((r) => ({ req: r, att: byReq[r.id] ?? null }));
});
const papersDone = computed(() => items.value.filter(({ att }) => att && att.review_status === 'verified' && !(att.linked && !att.linked.valid)).length);

const canUpload = computed(() => ['pending', 'processing', 'needs_resubmission'].includes(props.doc.status));
const needsInput = (att) => canUpload.value && (!att || att.needs_action);
const uploadError = ref({}); // keyed by requirement id
const uploading = ref(null); // requirement id
const paying = ref(false);

function uploadItem(req, event) {
    const file = event.target.files[0];
    if (file) uploadFile(req, file, event.target);
}

function uploadFile(req, file, input = null) {
    const err = checkFile(file);
    if (err) {
        uploadError.value = { ...uploadError.value, [req.id]: err };
        if (input) input.value = '';
        return;
    }

    uploadError.value = { ...uploadError.value, [req.id]: null };
    uploading.value = req.id;
    router.post(route('documents.resubmit', [props.doc.id, req.id]), { file }, {
        forceFormData: true,
        preserveScroll: true,
        onError: (errors) => (uploadError.value = { ...uploadError.value, [req.id]: errors.file ?? 'Upload failed. Please try again.' }),
        onFinish: () => {
            uploading.value = null;
            if (input) input.value = '';
        },
    });
}

function linkItem(req, docId) {
    uploadError.value = { ...uploadError.value, [req.id]: null };
    uploading.value = req.id;
    router.post(route('documents.link', [props.doc.id, req.id]), { document_id: docId }, {
        preserveScroll: true,
        onError: (errors) => (uploadError.value = { ...uploadError.value, [req.id]: errors.document_id ?? 'Could not link that document.' }),
        onFinish: () => (uploading.value = null),
    });
}

function payOnline() {
    // The server answers with a redirect to the payment checkout
    router.post(route('documents.pay', props.doc.id), {}, { onStart: () => (paying.value = true), onFinish: () => (paying.value = false) });
}
</script>

<template>
    <article class="relative pt-7" :data-drawer="drawer" :aria-label="`${doc.document_type}, ${label(doc.status)}`">
        <!-- Folder tab -->
        <span :class="['absolute left-0 top-0 z-10 flex h-[29px] items-center gap-1.5 rounded-t-xl border border-b-0 px-3 text-[11px] font-bold uppercase tracking-wide', tone.tab]">
            <component :is="isCity ? Building2 : Landmark" class="h-3.5 w-3.5" aria-hidden="true" />
            {{ isCity ? 'City Hall' : 'Barangay' }}
        </span>

        <div :class="['rounded-2xl rounded-tl-none border shadow-sm', tone.shell]">
            <!-- Front of the folder -->
            <button type="button" :aria-expanded="open" :aria-controls="panelId" @click="open = !open"
                    class="flex w-full items-start gap-3 rounded-2xl rounded-tl-none p-4 text-left focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-inset focus-visible:ring-[#3D2470]">
                <span :class="['mt-0.5 flex h-10 w-10 shrink-0 items-center justify-center rounded-xl', tone.icon]">
                    <FileText class="h-5 w-5" aria-hidden="true" />
                </span>
                <span class="min-w-0 flex-1">
                    <span class="block text-base font-bold leading-snug text-[#1B1340]">{{ doc.document_type }}</span>
                    <span v-if="doc.purpose && !purposeless.includes(doc.document_type)" class="block text-sm text-gray-600">For: {{ doc.purpose }}</span>
                    <span class="mt-1 block text-xs text-gray-600">
                        <span class="select-all rounded bg-white/70 px-1.5 py-0.5 font-mono text-gray-800">{{ doc.tracking_number }}</span>
                        <span v-if="fmtDate(doc.created_at)"> · Filed {{ fmtDate(doc.created_at) }}</span>
                    </span>
                </span>
                <span class="flex shrink-0 flex-col items-end gap-2">
                    <span :class="['rounded-full px-2.5 py-0.5 text-xs font-bold', statusInfo[doc.status]?.tone ?? 'bg-gray-100 text-gray-800']">{{ label(doc.status) }}</span>
                    <ChevronDown :class="['h-5 w-5 text-gray-500 transition motion-reduce:transition-none', open ? 'rotate-180' : '']" aria-hidden="true" />
                </span>
            </button>

            <!-- Tracker: always visible, so progress can be read without opening anything -->
            <ol v-if="showTracker" class="flex items-start px-4 pb-4" aria-label="Progress">
                <li v-for="(s, i) in stages" :key="s.key" class="flex flex-1 items-start last:flex-none"
                    :aria-current="i === current ? 'step' : undefined">
                    <span class="flex w-16 flex-col items-center gap-1 text-center">
                        <span :class="['flex h-7 w-7 items-center justify-center rounded-full text-xs font-bold',
                                       i <= current ? 'bg-[#3D2470] text-white' : 'bg-white text-gray-500 ring-1 ring-gray-300']">
                            <Check v-if="stageChecked(i)" class="h-4 w-4" aria-hidden="true" /><template v-else>{{ i + 1 }}</template>
                        </span>
                        <span :class="['text-[11px] leading-tight', i <= current ? 'font-semibold text-[#1B1340]' : 'text-gray-600']">{{ s.label }}</span>
                        <span v-if="stageDate(i)" class="text-[10px] leading-tight text-gray-600">{{ stageDate(i) }}</span>
                    </span>
                    <span v-if="i < stages.length - 1" class="mx-1 mt-3.5 h-0.5 flex-1" :class="i < current ? 'bg-[#3D2470]' : 'bg-gray-300'" aria-hidden="true"></span>
                </li>
            </ol>

            <!-- Closed folders have no tracker; say why in a line -->
            <p v-else-if="doc.remarks" class="mx-4 mb-4 line-clamp-2 rounded-xl bg-white/70 p-3 text-sm text-gray-700">
                <strong>Staff remarks:</strong> {{ doc.remarks }}
            </p>

            <!-- Quick actions on the front -->
            <div v-if="attention || canDownload" class="flex flex-wrap items-center gap-2 px-4 pb-4">
                <button v-if="attention" type="button" @click="open = true"
                        class="inline-flex items-center gap-1.5 rounded-full bg-[#F04A2B] px-3 py-1.5 text-xs font-bold text-white hover:bg-[#D93C1E] focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#F04A2B] focus-visible:ring-offset-2">
                    <AlertTriangle class="h-3.5 w-3.5" aria-hidden="true" /> Needs your action
                </button>
                <a v-if="canDownload" :href="route('documents.pdf', doc.id)" target="_blank" rel="noopener"
                   class="inline-flex items-center gap-1.5 rounded-full bg-emerald-700 px-3 py-1.5 text-xs font-bold text-white hover:bg-emerald-800 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-emerald-700 focus-visible:ring-offset-2">
                    <Download class="h-3.5 w-3.5" aria-hidden="true" /> Download PDF certificate
                </a>
            </div>

            <!-- Inside the folder -->
            <div v-if="open" :id="panelId" :class="['space-y-3 border-t border-dashed px-4 pb-4 pt-4', tone.rule]">
                <p v-if="statusText" class="flex items-start gap-2 text-sm text-[#1B1340]/85">
                    <XCircle v-if="doc.status === 'rejected'" class="mt-0.5 h-4 w-4 shrink-0 text-red-600" aria-hidden="true" />
                    {{ statusText }}
                </p>
                <p v-if="doc.remarks && showTracker" class="rounded-xl bg-white p-3 text-sm text-gray-700 shadow-sm ring-1 ring-black/5">
                    <strong>Staff remarks:</strong> {{ doc.remarks }}
                </p>
                <p v-if="doc.updated_at" class="text-xs text-gray-600">Last update {{ fmtDate(doc.updated_at) }}</p>

                <!-- Papers: what was asked for, and where each one stands -->
                <section v-if="items.length" aria-label="Papers in this folder">
                    <h4 class="mb-2 flex items-center justify-between gap-2 text-xs font-bold uppercase tracking-wide text-[#3D2470]">
                        <span class="flex items-center gap-1.5"><Paperclip class="h-3.5 w-3.5" aria-hidden="true" /> Papers in this folder</span>
                        <span class="font-semibold normal-case tracking-normal text-gray-600">{{ papersDone }} of {{ items.length }} verified</span>
                    </h4>
                    <ul class="space-y-2">
                        <li v-for="{ req, att } in items" :key="req.id" class="rounded-xl bg-white p-3 shadow-sm ring-1 ring-black/5">
                            <div class="flex items-start justify-between gap-3">
                                <div class="min-w-0">
                                    <p class="text-sm font-semibold text-[#1B1340]">{{ req.name }}</p>
                                    <p v-if="att?.linked" class="flex items-center gap-1 truncate text-xs text-gray-600">
                                        <Link2 class="h-3 w-3 shrink-0" aria-hidden="true" /> Linked {{ att.linked.tracking_number }}
                                        <span v-if="att.linked.valid" class="font-semibold text-emerald-700">· system-verified</span>
                                    </p>
                                    <p v-else-if="att" class="truncate text-xs text-gray-600">{{ att.original_name }}</p>
                                </div>
                                <span class="shrink-0 rounded-full px-2.5 py-0.5 text-xs font-bold capitalize"
                                      :class="att ? (att.linked && !att.linked.valid ? 'bg-red-100 text-red-900' : attachmentStyle[att.review_status]) : 'bg-gray-100 text-gray-700'">
                                    {{ att ? (att.linked && !att.linked.valid ? 'no longer valid' : att.review_status) : 'not provided' }}
                                </span>
                            </div>

                            <p v-if="att?.review_status === 'rejected' && att.reviewer_remarks" class="mt-2 rounded-xl bg-red-50 p-2.5 text-sm text-red-800">
                                <strong>Why:</strong> {{ att.reviewer_remarks }}
                            </p>
                            <p v-if="att?.linked && !att.linked.valid" class="mt-2 rounded-xl bg-red-50 p-2.5 text-sm text-red-800">
                                The linked {{ req.satisfied_by_type }} was revoked or is too old. Link a current one or upload a copy.
                            </p>

                            <!-- Provide or replace this paper -->
                            <div v-if="needsInput(att)" class="mt-2 space-y-2">
                                <template v-if="isIssued(req)">
                                    <button v-for="d in linkable[req.id] ?? []" :key="d.id" type="button"
                                            :disabled="uploading === req.id" @click="linkItem(req, d.id)"
                                            class="flex w-full items-center gap-2 rounded-xl bg-white px-3 py-2 text-left text-sm ring-1 ring-gray-200 hover:ring-[#3D2470]/40">
                                        <BadgeCheck class="h-4 w-4 shrink-0 text-emerald-600" aria-hidden="true" />
                                        <span class="min-w-0 truncate">Link my approved {{ d.document_type }}
                                            <span class="font-mono text-xs text-gray-600">{{ d.tracking_number }}</span></span>
                                    </button>
                                    <button v-if="!(linkable[req.id] ?? []).length && !inProgress[req.id]" type="button"
                                            @click="emit('request-first', doc.document_type, req.satisfied_by_type)"
                                            class="inline-flex items-center gap-2 rounded-xl bg-[#F04A2B] px-3 py-2 text-sm font-bold text-white hover:bg-[#D93C1E]">
                                        <Send class="h-4 w-4" aria-hidden="true" /> Request your {{ req.satisfied_by_type }} first
                                    </button>
                                    <p v-else-if="!(linkable[req.id] ?? []).length" class="text-sm text-sky-900">
                                        Your {{ req.satisfied_by_type }} is still being processed. Come back once it is approved.
                                    </p>
                                </template>

                                <CameraCapture v-if="isCamera(req)" :allow-fallback="req.allow_upload_fallback"
                                               :busy="uploading === req.id" @captured="uploadFile(req, $event)" />

                                <label v-else-if="!isIssued(req) || req.allow_upload_fallback"
                                       class="inline-flex cursor-pointer items-center gap-2 rounded-xl bg-[#F1E8F6] px-3 py-2 text-sm font-semibold text-[#3D2470] hover:bg-[#E8DAF1]">
                                    <Upload class="h-4 w-4" aria-hidden="true" />
                                    {{ uploading === req.id ? 'Uploading…' : att ? 'Upload a new file' : 'Upload file' }}
                                    <input type="file" accept=".jpg,.jpeg,.png,.pdf" class="sr-only" :aria-label="`${att ? 'Upload a new file for' : 'Upload'} ${req.name}`"
                                           :disabled="uploading === req.id" @change="uploadItem(req, $event)" />
                                </label>
                            </div>
                            <p v-if="uploadError[req.id]" role="alert" class="mt-1 text-sm text-red-700">{{ uploadError[req.id] }}</p>
                        </li>
                    </ul>
                </section>

                <!-- Fee, assessed when staff approved the request -->
                <div v-if="doc.status === 'approved' && Number(doc.fee_total) > 0" class="rounded-xl bg-white p-4 shadow-sm ring-1 ring-black/5">
                    <p class="font-bold text-[#1B1340]">Amount due at the counter: {{ peso(doc.fee_total) }}</p>
                    <ul v-if="doc.fee_breakdown?.lines?.length" class="mt-2 space-y-1 text-sm text-gray-700">
                        <li v-for="l in doc.fee_breakdown.lines" :key="l.label" class="flex justify-between gap-3">
                            <span>{{ l.label }}</span><span class="tabular-nums">{{ peso(l.amount) }}</span>
                        </li>
                    </ul>
                    <p class="mt-2 text-xs text-gray-600">Pay at the counter, or online below. The clerk will check these details against your QR code and tracking number.</p>
                    <button type="button" :disabled="paying" @click="payOnline"
                            class="mt-3 inline-flex items-center gap-2 rounded-xl bg-[#3D2470] px-4 py-2 text-sm font-bold text-white hover:bg-[#2E1B58] disabled:opacity-50">
                        <CreditCard class="h-4 w-4" aria-hidden="true" /> {{ paying ? 'Opening checkout…' : 'Pay online' }}
                    </button>
                    <p v-if="convenienceFee > 0" class="mt-1 text-xs text-gray-600">Online payments add a {{ peso(convenienceFee) }} convenience fee. Your document is released as soon as the payment goes through.</p>
                </div>

                <!-- Verification QR -->
                <div v-if="['approved', 'released'].includes(doc.status) && doc.verify_url" class="flex flex-wrap items-center gap-4 rounded-xl bg-white p-4 shadow-sm ring-1 ring-black/5">
                    <img :src="route('documents.qr', doc.id)" alt="Verification QR code" loading="lazy" class="h-28 w-28 rounded-lg bg-white p-1 ring-1 ring-gray-200" />
                    <div class="min-w-0 flex-1 text-sm text-gray-800">
                        <p class="flex items-center gap-1.5 font-bold text-[#1B1340]"><QrCode class="h-4 w-4" aria-hidden="true" /> Your verification QR</p>
                        <p class="mt-1">{{ doc.status === 'released' ? 'Valid. Let others scan this to confirm your document is genuine.' : 'Show this at the counter. It becomes valid once the document is released.' }}</p>
                        <p v-if="doc.status === 'approved'" class="mt-2 font-semibold">Bring: {{ bringFor(doc.document_type).join(' · ') }}</p>
                        <a :href="doc.verify_url" target="_blank" rel="noopener" class="mt-2 inline-block font-semibold text-[#3D2470] underline">Open verification page</a>
                    </div>
                </div>

                <!-- Claimed -->
                <div v-if="doc.status === 'released'" class="rounded-xl bg-white p-4 text-sm text-gray-800 shadow-sm ring-1 ring-black/5">
                    <p class="flex items-center gap-1.5 font-bold text-emerald-800"><BadgeCheck class="h-4 w-4" aria-hidden="true" /> Issued</p>
                    <p class="mt-1">
                        Released on {{ fmtDate(doc.released_at) }}<span v-if="doc.official_receipt_no"> · OR no. {{ doc.official_receipt_no }}</span>.
                        You can use it as a requirement for other requests.
                    </p>
                    <a v-if="canDownload" :href="route('documents.pdf', doc.id)" target="_blank" rel="noopener"
                       class="mt-3 inline-flex items-center gap-2 rounded-xl bg-emerald-700 px-4 py-2 text-sm font-bold text-white hover:bg-emerald-800">
                        <Download class="h-4 w-4" aria-hidden="true" /> Download PDF certificate
                    </a>
                </div>
            </div>
        </div>
    </article>
</template>