<script setup>
/**
 * The cabinet: one drawer per stage of a request. Pressing a drawer files the list below down to it;
 * pressing it again shows everything. Counts always cover all requests, so they never jump around.
 *
 *   <CabinetDrawers v-model="drawer" :drawers="[{ key, label, hint, count, attention }]" :total="12" />
 */
import { Archive } from 'lucide-vue-next';

defineProps({
    drawers: { type: Array, required: true },
    modelValue: { type: String, default: null },
    total: { type: Number, default: 0 },
});
const emit = defineEmits(['update:modelValue']);
</script>

<template>
    <section aria-label="Request cabinet" class="rounded-3xl bg-[#3D2470] p-3 shadow-sm sm:p-4">
        <div class="mb-3 flex items-center justify-between gap-3 px-1 text-white">
            <h3 class="flex items-center gap-2 text-sm font-bold"><Archive class="h-4 w-4" aria-hidden="true" /> Your cabinet</h3>
            <p class="text-xs text-white/75">{{ total }} {{ total === 1 ? 'request' : 'requests' }} filed</p>
        </div>

        <div class="grid grid-cols-2 gap-2.5 sm:grid-cols-4" role="group" aria-label="Open a drawer">
            <button v-for="d in drawers" :key="d.key" type="button" :aria-pressed="modelValue === d.key"
                    @click="emit('update:modelValue', modelValue === d.key ? null : d.key)"
                    :class="['group flex flex-col rounded-2xl p-3 text-left transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white focus-visible:ring-offset-2 focus-visible:ring-offset-[#3D2470] motion-reduce:transition-none',
                             modelValue === d.key ? 'bg-white shadow-md ring-2 ring-[#F04A2B]' : 'bg-[#F1E8F6] hover:bg-white']">
                <span class="flex items-start justify-between gap-2">
                    <span class="rounded-md border border-[#3D2470]/20 bg-white px-2 py-0.5 text-[10px] font-bold uppercase leading-tight tracking-wide text-[#3D2470]">{{ d.label }}</span>
                    <span v-if="d.attention" class="shrink-0 rounded-full bg-[#F04A2B] px-1.5 py-0.5 text-[10px] font-bold leading-tight text-white">
                        {{ d.attention }} to do<span class="sr-only"> in {{ d.label }}</span>
                    </span>
                </span>
                <span class="mt-2 block text-3xl font-extrabold tabular-nums leading-none text-[#1B1340]">{{ d.count }}</span>
                <span class="mt-1 block text-xs text-[#1B1340]/70">{{ d.hint }}</span>
                <!-- drawer handle -->
                <span :class="['mx-auto mt-3 block h-1.5 w-12 rounded-full transition motion-reduce:transition-none', modelValue === d.key ? 'bg-[#F04A2B]' : 'bg-[#3D2470]/30 group-hover:bg-[#3D2470]/50']" aria-hidden="true"></span>
            </button>
        </div>
    </section>
</template>