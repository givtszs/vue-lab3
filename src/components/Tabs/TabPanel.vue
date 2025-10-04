<script setup>
import { inject } from 'vue';

const props = defineProps({
    id: {
        type: String,
        required: true,
    },
});

const { activeTab } = inject('activeTab');
</script>

<template>
    <div v-if="activeTab.id === props.id">
        <slot />
    </div>
</template>