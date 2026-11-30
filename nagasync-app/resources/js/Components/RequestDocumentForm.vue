<script setup>
/**
 * The document request form. One component serves both places a resident can start a request:
 * the Documents page (embedded = false) and the popup opened from Services (embedded = true),
 * so the fields, requirements and validation messages can never drift apart.
 *
 *   <RequestDocumentForm :data="{ groups, requirements, linkable, inProgress, purposeless, purposes, personalFields }"
 *                        initial-type="Barangay Clearance" embedded @submitted="..." />
 *
 * Emits `submitted` with { type, resumeFor }. Exposes `requestNow(fromType, prerequisiteType)`
 * (jump to a prerequisite) and `dirty` (something was typed or attached).
 */
import CameraCapture from '@/Components/CameraCapture.vue';
import PurposeStep from '@/Components/PurposeStep.vue';
import { bringFor, checkFile, hintFor, isCamera, isIssued } from '@/utils/documentForm';
import { useForm, usePage } from '@inertiajs/vue3';
import { BadgeCheck, Building2, Check, ClipboardCheck, FileText, Landmark, Link2, Paperclip, Send } from 'lucide-vue-next';
import { computed, nextTick, onMounted, ref, watch } from 'vue';

const props = defineProps({
    data: { type: Object, required: true },
    initialType: { type: String, default: null },
    initialResumeFor: { type: String, default: null }, // the request that needs this one (shows the banner from the start)
    embedded: { type: Boolean, default: false },
});
const emit = defineEmits(['submitted']);

// ---- What the server sent --------------------------------------------------
const groups = computed(() => props.data.groups ?? { barangay: [], city: [] });
const allRequirements = computed(() => props.data.requirements ?? {});
const linkable = computed(() => props.data.linkable ?? {});
const inProgress = computed(() => props.data.inProgress ?? {});
const purposeless = computed(() => props.data.purposeless ?? []);
const purposeMap = computed(() => props.data.purposes ?? {});
const fieldMap = computed(() => props.data.personalFields ?? {});

const isCityType = (t) => (groups.value.city ?? []).includes(t);

// ---- State -----------------------------------------------------------------
const root = ref(null);
const tab = ref(isCityType(props.initialType) ? 'city' : 'barangay'); // 'barangay' | 'city'
const form = useForm({ document_type: '', purpose: '', purpose_key: null, personal_info: {}, files: {}, links: {} });
const resumeFor = ref(props.initialResumeFor); // type the resident started from, when they came here for a prerequisite
const uploadKey = ref(0); // bump to clear the <input type="file"> elements
const fileErrors = ref({}); // client-side errors keyed by requirement id

// In the popup the type is already chosen, so the picker stays hidden until "Change" is pressed
const choosing = ref(!props.initialType);
const showPicker = computed(() => !props.embedded || choosing.value || !form.document_type);

const visibleTypes = computed(() => groups.value?.[tab.value] ?? []);
const label = (s) => String(s ?? '').replace(/_/g, ' ');

function setTab(t) {
    tab.value = t;
    form.document_type = '';
    resumeFor.value = null;
}
function pick(t) {
    form.document_type = t;
    choosing.value = false;
}

// ---- Derived ---------------------------------------------------------------
// Only the requirements that apply to the chosen purpose (purpose_keys empty = every purpose)
const reqs = computed(() => (allRequirements.value[form.document_type] ?? [])
    .filter((r) => !r.purpose_keys?.length || (form.purpose_key && r.purpose_keys.includes(form.purpose_key))));
const purposeList = computed(() => purposeMap.value[form.document_type] ?? []);
const fieldList = computed(() => fieldMap.value[form.document_type] ?? []);
const hasPurposeList = computed(() => purposeList.value.length > 0);
const missingInfo = computed(() => fieldList.value.filter((f) => f.required && !String(form.personal_info?.[f.key] ?? '').trim()));
const satisfied = (r) => !!(form.files[r.id] || form.links[r.id]);
const missingRequired = computed(() => reqs.value.filter((r) => r.is_required && !satisfied(r)));
const isPurposeless = computed(() => purposeless.value.includes(form.document_type));
// City Hall documents cannot be approved without configured requirements,
// so do not let one be submitted until City Hall has set them up.
const cityNotConfigured = computed(() => isCityType(form.document_type) && !reqs.value.length);

const purposeOk = computed(() => (hasPurposeList.value ? !!form.purpose_key : (isPurposeless.value || !!form.purpose.trim())));
const canSubmit = computed(() =>
    !!form.document_type
    && purposeOk.value
    && !missingInfo.value.length
    && !missingRequired.value.length
    && !cityNotConfigured.value,
);

const selected = computed(() => form.document_type);
const step = computed(() => (
    !form.document_type ? 1
        : !purposeOk.value || missingInfo.value.length ? 2
            : missingRequired.value.length ? 3 : 4
));

// Something typed or attached (choosing a type alone is not worth a "discard?" prompt)
const dirty = computed(() => !!(
    form.purpose.trim()
    || form.purpose_key
    || Object.values(form.personal_info ?? {}).some((v) => String(v ?? '').trim())
    || Object.keys(form.files).length
    || Object.keys(form.links).length
));

// Prerequisites shown as badges on city document cards
const prerequisitesFor = (t) => (allRequirements.value[t] ?? []).filter((r) => isIssued(r) && r.is_required);

const purposeChips = ['Employment', 'School', 'Scholarship', 'Medical assistance', 'Bank / ID application', 'Business'];

// ---- Watchers ---------------------------------------------------------------
// Switching type invalidates anything already attached
watch(() => form.document_type, () => {
    form.purpose = '';
    form.purpose_key = null;
    form.personal_info = {};
    form.files = {};
    form.links = {};
    fileErrors.value = {};
    uploadKey.value++;
});

// Changing the purpose can remove requirements (e.g. no cedula for students): drop what no longer applies
watch(reqs, (list) => {
    const ids = new Set(list.map((r) => String(r.id)));
    form.files = Object.fromEntries(Object.entries(form.files).filter(([id]) => ids.has(String(id))));
    form.links = Object.fromEntries(Object.entries(form.links).filter(([id]) => ids.has(String(id))));
    uploadKey.value++;
});

onMounted(() => {
    if (props.initialType) form.document_type = props.initialType;
});

// ---- Files and links ---------------------------------------------------------
function pickFile(req, event) {
    const file = event.target.files[0];
    const next = { ...form.files };
    const err = checkFile(file);

    if (!file || err) {
        delete next[req.id];
        event.target.value = '';
    } else {
        next[req.id] = file;
        // a copy replaces any linked document for this requirement
        if (form.links[req.id]) {
            const links = { ...form.links };
            delete links[req.id];
            form.links = links;
        }
    }
    form.files = next;
    fileErrors.value = { ...fileErrors.value, [req.id]: err };
}

// Live camera photo for a requirement
function setCaptured(req, file) {
    const err = checkFile(file);
    fileErrors.value = { ...fileErrors.value, [req.id]: err };
    if (err) return;
    form.files = { ...form.files, [req.id]: file };
}
function clearCaptured(req) {
    const next = { ...form.files };
    delete next[req.id];
    form.files = next;
}

function toggleLink(req, docId) {
    const links = { ...form.links };
    if (links[req.id] === docId) {
        delete links[req.id];
    } else {
        links[req.id] = docId;
        const files = { ...form.files };
        delete files[req.id];
        form.files = files;
        uploadKey.value++;
    }
    form.links = links;
}

// "Request it now": jump to the form for the prerequisite, on the tab where that type lives
async function requestNow(fromType, prerequisiteType) {
    resumeFor.value = fromType;
    tab.value = isCityType(prerequisiteType) ? 'city' : 'barangay';
    choosing.value = false;
    form.document_type = prerequisiteType;
    await nextTick();
    root.value?.scrollIntoView?.({ behavior: 'smooth', block: 'start' });
}

// ---- Submit ------------------------------------------------------------------
const submit = () => form.post(route('documents.store'), {
    forceFormData: true,
    preserveScroll: true,
    onSuccess: () => {
        // The server flashes the tracking number (also written inside the success message)
        const flash = usePage().props.flash ?? {};
        const trackingNumber = flash.tracking_number ?? String(flash.success ?? '').match(/NS-[A-Z0-9-]+/)?.[0] ?? null;
        const result = { type: form.document_type, resumeFor: resumeFor.value, trackingNumber };
        form.reset();
        resumeFor.value = null;
        fileErrors.value = {};
        uploadKey.value++;
        emit('submitted', result);
    },
});

defineExpose({ requestNow, dirty });
</script>

<template>
    <form ref="root" :class="embedded ? 'space-y-6' : 'space-y-6 rounded-3xl bg-white p-5 shadow-sm ring-1 ring-black/5 sm:p-6'"
          @submit.prevent="submit">
        <!-- Level tabs -->
        <div v-if="showPicker" class="grid grid-cols-2 gap-2 rounded-2xl bg-gray-100 p-1" role="tablist">
            <button type="button" role="tab" :aria-selected="tab === 'barangay'" @click="setTab('barangay')"
                    class="flex items-center justify-center gap-2 rounded-xl px-3 py-2.5 text-sm font-bold transition"
                    :class="tab === 'barangay' ? 'bg-white text-[#3D2470] shadow-sm' : 'text-gray-500 hover:text-[#3D2470]'">
                <Landmark class="h-4 w-4" aria-hidden="true" /> Barangay documents
            </button>
            <button type="button" role="tab" :aria-selected="tab === 'city'" @click="setTab('city')"
                    class="flex items-center justify-center gap-2 rounded-xl px-3 py-2.5 text-sm font-bold transition"
                    :class="tab === 'city' ? 'bg-white text-[#3D2470] shadow-sm' : 'text-gray-500 hover:text-[#3D2470]'">
                <Building2 class="h-4 w-4" aria-hidden="true" /> City Hall documents
            </button>
        </div>

        <!-- Banner when the resident came here to get a prerequisite -->
        <div v-if="resumeFor" class="flex items-start gap-3 rounded-2xl bg-sky-50 p-4 text-sm text-sky-900 ring-1 ring-sky-200">
            <Link2 class="mt-0.5 h-5 w-5 shrink-0" aria-hidden="true" />
            <p>
                You are requesting this because your <strong>{{ resumeFor }}</strong> needs it.
                After it is approved, request your <strong>{{ resumeFor }}</strong> again and link it, no re-upload needed.
            </p>
        </div>

        <!-- Step 1: choose the document -->
        <div v-if="showPicker">
            <h3 class="text-lg font-extrabold text-[#3D2470]">
                <span class="mr-2 inline-flex h-7 w-7 items-center justify-center rounded-full text-sm text-white"
                      :class="step > 1 ? 'bg-emerald-500' : 'bg-[#F04A2B]'">
                    <Check v-if="step > 1" class="h-4 w-4" aria-hidden="true" /><template v-else>1</template>
                </span>
                What document do you need?
            </h3>
            <p v-if="tab === 'city'" class="mt-1 text-sm text-gray-500">
                City Hall documents often need barangay documents first. If you already have them approved here, you can reuse them.
            </p>
            <div class="mt-3 grid gap-3 sm:grid-cols-2" role="radiogroup" aria-label="Document type">
                <button v-for="t in visibleTypes" :key="t" type="button" role="radio" :aria-checked="selected === t"
                        @click="pick(t)"
                        class="flex items-start gap-3 rounded-2xl p-4 text-left ring-1 transition focus:outline-none focus-visible:ring-2 focus-visible:ring-[#F04A2B]"
                        :class="selected === t ? 'bg-[#F1E8F6] ring-2 ring-[#3D2470]' : 'bg-white ring-gray-200 hover:ring-[#3D2470]/40'">
                    <span class="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-[#F1E8F6] text-[#3D2470]">
                        <FileText class="h-5 w-5" aria-hidden="true" />
                    </span>
                    <span class="min-w-0">
                        <span class="block font-bold text-[#1B1340]">{{ t }}</span>
                        <span class="block text-sm text-gray-500">{{ hintFor(t) }}</span>
                        <span v-if="prerequisitesFor(t).length" class="mt-2 flex flex-wrap gap-1.5">
                            <span v-for="p in prerequisitesFor(t)" :key="p.id"
                                  class="inline-flex items-center gap-1 rounded-full bg-amber-100 px-2 py-0.5 text-[11px] font-semibold text-amber-800">
                                <Link2 class="h-3 w-3" aria-hidden="true" /> Needs {{ p.satisfied_by_type }}
                            </span>
                        </span>
                    </span>
                </button>
            </div>
            <p v-if="form.errors.document_type" role="alert" class="mt-2 text-sm text-red-600">{{ form.errors.document_type }}</p>
        </div>

        <!-- Popup: the chosen document, with a way to change it -->
        <div v-else class="flex items-start justify-between gap-3 rounded-2xl bg-[#F1E8F6] p-4">
            <div class="min-w-0">
                <p class="text-xs font-bold uppercase tracking-wide text-[#3D2470]/60">{{ isCityType(selected) ? 'City Hall' : 'Barangay' }}</p>
                <p class="font-bold text-[#1B1340]">{{ selected }}</p>
                <p class="text-sm text-gray-600">{{ hintFor(selected) }}</p>
            </div>
            <button type="button" @click="choosing = true"
                    class="shrink-0 rounded-lg px-2 py-1 text-sm font-bold text-[#3D2470] underline focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#3D2470]">
                Change
            </button>
        </div>
        <p v-if="!showPicker && form.errors.document_type" role="alert" class="rounded-2xl bg-red-50 p-3 text-sm text-red-700">{{ form.errors.document_type }}</p>

        <!-- Step 2: purpose list (with fees) and the details printed on the certificate -->
        <div v-if="selected && (hasPurposeList || fieldList.length)">
            <h3 class="mb-3 text-lg font-extrabold text-[#3D2470]">
                <span class="mr-2 inline-flex h-7 w-7 items-center justify-center rounded-full text-sm text-white"
                      :class="step > 2 ? 'bg-emerald-500' : step === 2 ? 'bg-[#F04A2B]' : 'bg-gray-300'">
                    <Check v-if="step > 2" class="h-4 w-4" aria-hidden="true" /><template v-else>2</template>
                </span>
                {{ hasPurposeList ? 'Purpose and your details' : 'Your details' }}
            </h3>
            <PurposeStep :purposes="purposeList" :fields="fieldList"
                         v-model:purpose-key="form.purpose_key" v-model:info="form.personal_info" :errors="form.errors" />
        </div>

        <!-- Free-text purpose: only for types with no purpose list. Skipped when the business itself is the purpose -->
        <div v-if="selected && !hasPurposeList && !isPurposeless">
            <h4 class="text-sm font-bold text-[#3D2470]">What is it for?</h4>
            <div class="mt-3 flex flex-wrap gap-2">
                <button v-for="c in purposeChips" :key="c" type="button" @click="form.purpose = c"
                        class="rounded-full px-4 py-1.5 text-sm font-medium ring-1 transition"
                        :class="form.purpose === c ? 'bg-[#3D2470] text-white ring-[#3D2470]' : 'bg-white text-[#3D2470] ring-[#3D2470]/30 hover:bg-[#F1E8F6]'">
                    {{ c }}
                </button>
            </div>
            <label class="sr-only" for="request-purpose">Purpose</label>
            <input id="request-purpose" v-model="form.purpose" placeholder="Or type your own reason (e.g. job application at ABC Corp)"
                   class="mt-3 w-full rounded-xl border-gray-300 focus:border-[#3D2470] focus:ring-[#3D2470]" />
            <p v-if="form.errors.purpose" role="alert" class="mt-2 text-sm text-red-600">{{ form.errors.purpose }}</p>
        </div>

        <!-- Step 3: requirements -->
        <div v-if="selected">
            <h3 class="text-lg font-extrabold text-[#3D2470]">
                <span class="mr-2 inline-flex h-7 w-7 items-center justify-center rounded-full text-sm text-white"
                      :class="step > 3 ? 'bg-emerald-500' : step === 3 ? 'bg-[#F04A2B]' : 'bg-gray-300'">
                    <Check v-if="step > 3" class="h-4 w-4" aria-hidden="true" /><template v-else>3</template>
                </span>
                Attach your requirements
            </h3>
            <p class="mt-1 text-sm text-gray-500">Staff will verify uploads before your request is approved. JPG, PNG or PDF, up to 5 MB each.</p>

            <p v-if="!reqs.length" class="mt-3 rounded-2xl p-4 text-sm"
               :class="cityNotConfigured ? 'bg-amber-50 text-amber-900' : 'bg-gray-50 text-gray-600'">
                <template v-if="cityNotConfigured">
                    City Hall has not finished setting up the requirements for this document yet, so it cannot be requested online right now. Please check back soon.
                </template>
                <template v-else>No documents are required for this request. You can submit it right away.</template>
            </p>

            <ul v-else :key="uploadKey" class="mt-3 space-y-3">
                <li v-for="r in reqs" :key="r.id" class="rounded-2xl p-4 ring-1"
                    :class="satisfied(r) ? 'bg-emerald-50 ring-emerald-200' : 'bg-white ring-gray-200'">
                    <div class="flex items-start justify-between gap-3">
                        <div>
                            <p class="font-bold text-[#1B1340]">
                                {{ r.name }}
                                <span v-if="r.is_required" class="text-[#F04A2B]" title="Required">*</span>
                                <span v-else class="text-xs font-normal text-gray-400">(optional)</span>
                            </p>
                            <p v-if="r.description" class="text-sm text-gray-500">{{ r.description }}</p>
                        </div>
                        <span v-if="satisfied(r)" class="flex shrink-0 items-center gap-1 text-xs font-semibold text-emerald-700">
                            <Check class="h-4 w-4" aria-hidden="true" /> {{ form.links[r.id] ? 'Linked' : 'Attached' }}
                        </span>
                    </div>

                    <!-- Issued-document requirement: reuse an approved NagaSync document -->
                    <div v-if="isIssued(r)" class="mt-3 space-y-2">
                        <template v-if="linkable[r.id]?.length">
                            <button v-for="doc in linkable[r.id]" :key="doc.id" type="button" @click="toggleLink(r, doc.id)"
                                    class="flex w-full items-center justify-between gap-3 rounded-xl px-3 py-2.5 text-left text-sm ring-1 transition"
                                    :class="form.links[r.id] === doc.id ? 'bg-white ring-2 ring-emerald-500' : 'bg-white ring-gray-200 hover:ring-[#3D2470]/40'">
                                <span class="flex min-w-0 items-center gap-2">
                                    <BadgeCheck class="h-4 w-4 shrink-0 text-emerald-600" aria-hidden="true" />
                                    <span class="min-w-0">
                                        <span class="block font-semibold text-[#1B1340]">Use my approved {{ doc.document_type }}</span>
                                        <span class="block truncate font-mono text-xs text-gray-500">{{ doc.tracking_number }} · issued {{ doc.issued_at }}</span>
                                    </span>
                                </span>
                                <span class="shrink-0 text-xs font-semibold" :class="form.links[r.id] === doc.id ? 'text-emerald-700' : 'text-[#3D2470]'">
                                    {{ form.links[r.id] === doc.id ? 'Selected' : 'Select' }}
                                </span>
                            </button>
                        </template>

                        <p v-else-if="inProgress[r.id]" class="rounded-xl bg-sky-50 p-3 text-sm text-sky-900 ring-1 ring-sky-200">
                            Your {{ r.satisfied_by_type }} request <span class="font-mono">{{ inProgress[r.id].tracking_number }}</span>
                            is still <strong>{{ label(inProgress[r.id].status) }}</strong>. Come back once it is approved.
                        </p>

                        <button v-else type="button" @click="requestNow(selected, r.satisfied_by_type)"
                                class="inline-flex items-center gap-2 rounded-xl bg-[#F04A2B] px-3 py-2 text-sm font-bold text-white hover:bg-[#D93C1E]">
                            <Send class="h-4 w-4" aria-hidden="true" /> Request your {{ r.satisfied_by_type }} first
                        </button>
                    </div>

                    <!-- Upload (the only option for plain requirements, a fallback for issued ones) -->
                    <CameraCapture v-if="isCamera(r)" class="mt-3" :file="form.files[r.id] ?? null"
                                   :allow-fallback="r.allow_upload_fallback"
                                   @captured="setCaptured(r, $event)" @cleared="clearCaptured(r)" />

                    <label v-else-if="!isIssued(r) || r.allow_upload_fallback"
                           class="mt-3 flex cursor-pointer flex-wrap items-center gap-3 text-sm">
                        <span class="inline-flex items-center gap-2 rounded-xl bg-[#F1E8F6] px-3 py-2 font-semibold text-[#3D2470] hover:bg-[#E8DAF1]">
                            <Paperclip class="h-4 w-4" aria-hidden="true" />
                            {{ form.files[r.id] ? 'Replace file' : isIssued(r) ? 'Or upload a copy instead' : 'Choose file' }}
                        </span>
                        <span v-if="form.files[r.id]" class="min-w-0 truncate text-gray-600">{{ form.files[r.id].name }}</span>
                        <input type="file" accept=".jpg,.jpeg,.png,.pdf" class="sr-only" :aria-label="`Attach ${r.name}`" @change="pickFile(r, $event)" />
                    </label>

                    <p v-if="fileErrors[r.id] || form.errors['files.' + r.id]" role="alert" class="mt-2 text-sm text-red-600">
                        {{ fileErrors[r.id] || form.errors['files.' + r.id] }}
                    </p>
                </li>
            </ul>

            <!-- What to bring when claiming (separate from the requirements above) -->
            <div class="mt-4 rounded-2xl bg-amber-50 p-4 ring-1 ring-amber-200">
                <p class="flex items-center gap-2 font-bold text-amber-900">
                    <ClipboardCheck class="h-5 w-5" aria-hidden="true" /> What to bring when you claim your {{ selected }}
                </p>
                <ul class="mt-2 space-y-1 text-sm text-amber-900">
                    <li v-for="item in bringFor(selected)" :key="item" class="flex items-start gap-2">
                        <Check class="mt-0.5 h-4 w-4 shrink-0" aria-hidden="true" /> {{ item }}
                    </li>
                </ul>
                <p class="mt-2 text-xs text-amber-800/80">
                    <template v-if="isCityType(selected)">City Hall assesses the fee where it depends on your declared amount. The amount appears on your approved request, and you pay it at the counter when you claim.</template>
                    <template v-else>Free documents are issued as soon as they are approved. Otherwise the fee is shown on your request and paid at the counter.</template>
                </p>
                <p class="mt-2 text-xs text-amber-800/80">You only need these once your request is approved.</p>
            </div>
        </div>

        <!-- Submit (sticks to the bottom of the popup so it is always in reach) -->
        <div :class="['flex flex-wrap items-center gap-x-4 gap-y-2 border-t pt-5', embedded ? 'sticky -bottom-5 z-10 -mx-5 -mb-5 bg-white px-5 pb-4 pt-3' : '']">
            <button :disabled="form.processing || !canSubmit"
                    class="inline-flex items-center gap-2 rounded-2xl bg-[#F04A2B] px-6 py-3 font-bold text-white shadow transition hover:bg-[#D93C1E] disabled:cursor-not-allowed disabled:opacity-40">
                <Send class="h-4 w-4" aria-hidden="true" />
                {{ form.processing ? 'Submitting…' : 'Submit request' }}
            </button>
            <p v-if="!form.document_type" class="text-sm text-gray-500">Choose a document first.</p>
            <p v-else-if="cityNotConfigured" class="text-sm text-amber-700">Requirements for this document are not set up yet.</p>
            <p v-else-if="!purposeOk" class="text-sm text-gray-500">{{ hasPurposeList ? 'Choose what it is for.' : 'Add a purpose to continue.' }}</p>
            <p v-else-if="missingInfo.length" class="text-sm text-gray-500">Fill in: {{ missingInfo.map((f) => f.label).join(', ') }}.</p>
            <p v-else-if="missingRequired.length" class="text-sm text-gray-500">
                Still needed: {{ missingRequired.map((r) => r.name).join(', ') }}.
            </p>
            <p v-else class="text-sm text-gray-500">
                Ready to submit: <strong>{{ form.document_type }}</strong><template v-if="!isPurposeless && (form.purpose || form.purpose_key)"> for <strong>{{ hasPurposeList ? purposeList.find((p) => p.key === form.purpose_key)?.label : form.purpose }}</strong></template>.
            </p>
        </div>
    </form>
</template>