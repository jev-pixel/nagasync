<script setup>
/**
 * The "request a document" popup: a full-height bottom sheet on phones, a centred dialog on larger
 * screens. It wraps RequestDocumentForm, so it asks for exactly what the Documents page asks for.
 *
 *   <RequestDocumentModal :open="open" :data="requestForm" type="Barangay Clearance" @close="open = false" />
 *
 * Accessible: focus moves into the dialog and is trapped there, Esc closes it, and focus returns to
 * the button that opened it. Closing with something typed or attached asks before discarding it.
 */
import ConfirmDialog from '@/Components/ConfirmDialog.vue';
import RequestDocumentForm from '@/Components/RequestDocumentForm.vue';
import { Link } from '@inertiajs/vue3';
import { BadgeCheck, X } from 'lucide-vue-next';
import { nextTick, onBeforeUnmount, ref, watch } from 'vue';

const props = defineProps({
    open: { type: Boolean, default: false },
    data: { type: Object, required: true }, // the same payload RequestDocumentForm takes
    type: { type: String, default: null }, // document type to start on
    resumeFor: { type: String, default: null }, // request that needs this one (prerequisite flow)
    showTrackLink: { type: Boolean, default: true }, // hide it on the page that already is the tracker
});
const emit = defineEmits(['close', 'submitted']);

const dialog = ref(null);
const doneEl = ref(null);
const formRef = ref(null);
const done = ref(null); // { type, resumeFor } once the request was sent
const discarding = ref(false);
const formKey = ref(0); // a fresh form every time the popup opens
let opener = null;

const lockScroll = (on) => document.documentElement.classList.toggle('overflow-hidden', on);

watch(() => props.open, async (isOpen) => {
    if (isOpen) {
        opener = document.activeElement;
        done.value = null;
        discarding.value = false;
        formKey.value++;
        lockScroll(true);
        await nextTick();
        dialog.value?.focus();
    } else {
        lockScroll(false);
        opener?.focus?.();
        opener = null;
    }
}, { immediate: true });

onBeforeUnmount(() => lockScroll(false));

// After sending, move focus to the confirmation so screen readers announce it
watch(done, async (v) => {
    if (!v) return;
    await nextTick();
    doneEl.value?.focus();
});

function requestClose() {
    if (!done.value && formRef.value?.dirty) {
        discarding.value = true;
        return;
    }
    emit('close');
}
function onSubmitted(result) {
    done.value = result;
    emit('submitted', result);
}
function discard() {
    discarding.value = false;
    emit('close');
}

// Keep Tab inside the dialog
const FOCUSABLE = 'a[href],button:not([disabled]),input:not([disabled]),select:not([disabled]),textarea:not([disabled]),[tabindex]:not([tabindex="-1"])';
function trap(e) {
    if (e.key !== 'Tab' || !dialog.value) return;
    const els = [...dialog.value.querySelectorAll(FOCUSABLE)];
    if (!els.length) {
        e.preventDefault();
        return;
    }
    const first = els[0];
    const last = els[els.length - 1];
    const active = document.activeElement;
    if (e.shiftKey && (active === first || active === dialog.value)) {
        e.preventDefault();
        last.focus();
    } else if (!e.shiftKey && active === last) {
        e.preventDefault();
        first.focus();
    }
}
</script>

<template>
    <Teleport to="body">
        <div v-if="open" class="fixed inset-0 z-50 flex items-end justify-center sm:items-center sm:p-6" @keydown.esc.stop.prevent="requestClose">
            <button type="button" tabindex="-1" aria-label="Close" class="absolute inset-0 bg-[#1B1340]/60" @click="requestClose"></button>

            <Transition appear
                        enter-active-class="transition duration-200 ease-out motion-reduce:transition-none"
                        enter-from-class="translate-y-8 opacity-0 sm:translate-y-0 sm:scale-95"
                        enter-to-class="translate-y-0 opacity-100 sm:scale-100">
                <div ref="dialog" role="dialog" aria-modal="true" aria-labelledby="request-modal-title" tabindex="-1"
                     class="relative flex max-h-[92dvh] w-full flex-col overflow-hidden rounded-t-3xl bg-white shadow-2xl focus:outline-none sm:max-w-2xl sm:rounded-3xl"
                     @keydown="trap" @scroll.passive="$event.currentTarget.scrollTop = 0">
                    <header class="flex shrink-0 items-center justify-between gap-3 border-b border-gray-100 px-5 py-3">
                        <h2 id="request-modal-title" class="text-lg font-extrabold text-[#3D2470]">
                            {{ done ? 'Request sent' : 'Request a document' }}
                        </h2>
                        <button type="button" aria-label="Close" @click="requestClose"
                                class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full text-gray-500 transition hover:bg-gray-100 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#3D2470]">
                            <X class="h-5 w-5" aria-hidden="true" />
                        </button>
                    </header>

                    <!-- `relative` matters: the form hides its file inputs with position:absolute (sr-only). Without it they are
                         placed against the dialog frame, escape this scroll area, and focusing one scrolls the whole frame
                         (header gone, blank space below). -->
                    <div class="relative min-h-0 flex-1 overflow-y-auto overscroll-contain p-5">
                        <!-- Sent -->
                        <div v-if="done" ref="doneEl" role="status" tabindex="-1" class="py-6 text-center focus:outline-none">
                            <BadgeCheck class="mx-auto h-12 w-12 text-emerald-500" aria-hidden="true" />
                            <h3 class="mt-4 text-xl font-extrabold text-[#3D2470]">Request submitted!</h3>
                            <p class="mx-auto mt-2 max-w-sm text-sm text-gray-600">
                                Staff will check your documents. Follow its progress under <strong>Activity</strong> and keep your tracking number.
                            </p>
                            <p v-if="done.trackingNumber" class="mx-auto mt-3 max-w-sm rounded-2xl bg-[#F1E8F6] p-3 text-sm text-[#3D2470]">
                                Tracking number<br><strong class="font-mono text-base tracking-wide">{{ done.trackingNumber }}</strong>
                            </p>
                            <p v-if="done.resumeFor" class="mx-auto mt-3 max-w-sm rounded-2xl bg-sky-50 p-3 text-sm text-sky-900">
                                Once it is approved, come back and continue your <strong>{{ done.resumeFor }}</strong>.
                            </p>
                            <div class="mt-6 flex flex-col gap-2 sm:flex-row sm:justify-center">
                                <Link v-if="showTrackLink" :href="route('documents.index')"
                                      class="inline-flex items-center justify-center rounded-2xl bg-[#F04A2B] px-6 py-3 font-bold text-white shadow hover:bg-[#D93C1E] focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#F04A2B] focus-visible:ring-offset-2">
                                    Track in Activity
                                </Link>
                                <button type="button" @click="emit('close')"
                                        class="inline-flex items-center justify-center rounded-2xl px-6 py-3 font-bold text-[#3D2470] ring-1 ring-[#3D2470]/30 hover:bg-[#F1E8F6] focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#3D2470]">
                                    Done
                                </button>
                            </div>
                        </div>

                        <RequestDocumentForm v-else :key="formKey" ref="formRef" embedded :data="data" :initial-type="type"
                                             :initial-resume-for="resumeFor" @submitted="onSubmitted" />
                    </div>
                </div>
            </Transition>

            <ConfirmDialog :open="discarding" title="Discard this request?"
                           message="What you filled in and attached will be lost."
                           confirm-label="Discard" cancel-label="Keep editing" tone="danger"
                           @confirm="discard" @cancel="discarding = false" />
        </div>
    </Teleport>
</template>