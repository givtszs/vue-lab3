<script setup>
import { computed, inject } from "vue";

const props = defineProps({
  id: {
    type: String,
    required: true,
  },
});

const { activeTab, setActiveTab } = inject("activeTab");

const tabStyle = computed(() => 
    activeTab.style || "inline-block p-4 text-blue-600 bg-gray-100 rounded-t-lg active"
);
</script>

<template>
  <li
    class="hover:cursor-pointer font-medium"
    :class="activeTab.id === props.id ? tabStyle.active : tabStyle.inactive"
    @click="setActiveTab(props.id)"
    :tabindex="0"
  >
    <slot />
  </li>
</template>
