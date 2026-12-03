<script setup lang="ts">
import type { HTMLAttributes } from 'vue';

const props = defineProps<{
    class?: HTMLAttributes['class'];
}>();
</script>

<template>
    <ul
        data-slot="sidebar-menu-sub"
        data-sidebar="menu-sub"
        :class="['sidebar-menu-sub d-flex flex-column gap-1 mx-3 px-2 py-1', props.class]"
    >
        <slot />
    </ul>
</template>

<style scoped>
.sidebar-menu-sub {
    min-width: 0;
    border-left: 1px solid var(--sidebar-border);
    transform: translateX(1px);
    list-style: none;
}

:global([data-collapsible="icon"]) .sidebar-menu-sub {
    display: none !important;
}
</style>