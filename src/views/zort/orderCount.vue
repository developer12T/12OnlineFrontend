<template>
  <div>
    <div class="flex items-center gap-1">
      <template v-for="card in cards" :key="card.key">
        <div v-if="isLoading" class="flex items-center bg-white rounded-lg p-2 shadow-md">
          <img :src="card.icon" width="30" :class="['mr-2 opacity-50', card.rounded ? 'rounded-lg' : '']" />
          <div class="flex items-center">
            <div :class="['w-6 h-6 border-2 border-t-transparent rounded-full animate-spin mr-2', card.spinner]"></div>
          </div>
        </div>
        <div v-else
          :class="[
            'flex items-center bg-white rounded-lg p-2 shadow-md border-2',
            selectable ? 'cursor-pointer hover:bg-gray-50' : '',
            selectable && modelValue === card.channel ? 'border-[#C81E1E]' : 'border-transparent'
          ]"
          :title="selectable ? (card.channel ? `แสดงเฉพาะ ${card.label}` : 'แสดงทุกช่องทาง') : ''"
          @click="select(card.channel)">
          <img :src="card.icon" width="30" :class="['mr-2', card.rounded ? 'rounded-lg' : '']" />
          <span class="text-md font-normal text-gray-500">{{ counts[card.key] }} รายการ</span>
        </div>
      </template>
    </div>
  </div>
</template>
<script>
import { computed } from "vue";

// Icons are bound with :src, which Vite does not rewrite for the /12Online/
// base path (only static src="/x.png" is), so prefix the base explicitly.
const BASE = import.meta.env.BASE_URL;
const CARDS = [
  { key: "total", channel: null, label: "ทุกช่องทาง", icon: `${BASE}all.png`, rounded: true, spinner: "border-blue-500" },
  { key: "shopee", channel: "Shopee", label: "Shopee", icon: `${BASE}shopee-icon.png`, spinner: "border-orange-500" },
  { key: "lazada", channel: "Lazada", label: "Lazada", icon: `${BASE}lazada-icon.png`, spinner: "border-blue-600" },
  { key: "makro", channel: "Makro", label: "Makro", icon: `${BASE}makro.png`, rounded: true, spinner: "border-green-500" },
  { key: "amaze", channel: "Amaze", label: "Amaze", icon: `${BASE}amaze.png`, spinner: "border-yellow-500" },
  { key: "tiktok", channel: "TIKTOK", label: "TikTok", icon: `${BASE}tiktok.png`, spinner: "border-yellow-500" },
];

export default {
  props: {
    data: {
      type: Array,
      required: true,
    },
    isLoading: Boolean,
    // When true, clicking a card selects that channel (v-model); clicking the
    // selected card again, or the "all" card, clears the selection.
    selectable: Boolean,
    modelValue: {
      type: String,
      default: null,
    },
  },
  emits: ["update:modelValue"],
  setup(props, { emit }) {
    const counts = computed(() => {
      const result = { total: props.data.length };
      for (const card of CARDS) {
        if (card.channel) {
          result[card.key] = props.data.filter((item) => item.saleschannel === card.channel).length;
        }
      }
      return result;
    });

    const select = (channel) => {
      if (!props.selectable) return;
      emit("update:modelValue", channel === props.modelValue ? null : channel);
    };

    return {
      cards: CARDS,
      counts,
      select,
    };
  },
};
</script>
