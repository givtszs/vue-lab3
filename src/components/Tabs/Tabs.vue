<script setup>
import { provide, reactive, ref, watch } from "vue";

const props = defineProps({
  defaultTab: {
    type: String,
    default: null,
    required: true,
  },
  variant: {
    type: String,
    default: "boxed",
    required: false,
  },
});

const tabStyles = {
  boxed: {
    active: "inline-block p-4 text-blue-600 bg-gray-100 rounded-t-lg",
    inactive:
      "inline-block p-4 rounded-t-lg hover:text-gray-600 hover:bg-gray-50",
  },
  underline: {
    active:
      "inline-block p-4 text-blue-600 border-b-2 border-blue-600 rounded-t-lg",
    inactive:
      "inline-block p-4 border-b-2 border-transparent rounded-t-lg hover:text-gray-600 hover:border-gray-300",
  },
  pills: {
    active: "inline-block px-4 py-3 text-white bg-blue-600 rounded-lg",
    inactive: "inline-block px-4 py-3 rounded-lg hover:text-gray-900 hover:bg-gray-100",
  },
};

const activeTab = reactive({
  id: props.defaultTab,
  style: tabStyles[props.variant],
});

function setActiveTab(tabId) {
  activeTab.id = tabId;
}

provide("activeTab", { activeTab, setActiveTab });
</script>

<template>
  <div class="w-full bg-white shadow-md shadow-gray-400 rounded-lg p-4">
    <ul class="w-full flex gap-1.5">
      <slot name="tabs" />
    </ul>

    <div class="bg-slate-100 p-4 my-2 rounded">
      <slot name="panels" />
    </div>
  </div>
</template>
