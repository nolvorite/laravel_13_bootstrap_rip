<script setup lang="ts">
import type { HTMLAttributes } from 'vue';

const props = defineProps<{
    class?: HTMLAttributes['class'];
}>();
</script>

<template>
    <div
        data-slot="sidebar-content"
        data-sidebar="content"
        :class="['d-flex flex-column flex-grow-1 gap-2 overflow-auto sidebar-content', props.class]"
    >
        <slot />
    </div>
</template>

<style scoped>
.sidebar-content {
    min-height: 0;
}

/* Hide scrolling when the sidebar is collapsed to icons */
:global([data-collapsible="icon"] [data-sidebar="content"]) {
    overflow: hidden !important;
}
</style>