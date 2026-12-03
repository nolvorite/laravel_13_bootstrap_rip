<script setup lang="ts">
import type { HTMLAttributes } from 'vue';

const props = defineProps<{
    class?: HTMLAttributes['class'];
}>();
</script>

<template>
    <div
        data-slot="sidebar-menu-badge"
        data-sidebar="menu-badge"
        :class="['sidebar-menu-badge position-absolute d-flex align-items-center justify-content-center rounded-2 px-1', props.class]"
    >
        <slot />
    </div>
</template>

<style scoped>
.sidebar-menu-badge {
    top: 50%;
    right: 0.25rem;
    transform: translateY(-50%);
    min-width: 1.25rem;
    height: 1.25rem;
    color: var(--sidebar-foreground);
    font-size: 0.75rem;
    font-weight: 500;
    line-height: 1rem;
    font-variant-numeric: tabular-nums;
    pointer-events: none;
    user-select: none;
}

/* Match the menu button's vertical position */
:global([data-sidebar="menu-button"][data-size="sm"]) ~ .sidebar-menu-badge {
    top: 0.25rem;
    transform: none;
}

:global([data-sidebar="menu-button"][data-size="default"]) ~ .sidebar-menu-badge {
    top: 0.375rem;
    transform: none;
}

:global([data-sidebar="menu-button"][data-size="lg"]) ~ .sidebar-menu-badge {
    top: 0.625rem;
    transform: none;
}

/* Match the menu button hover/active text color */
:global([data-sidebar="menu-button"]:hover) ~ .sidebar-menu-badge,
:global([data-sidebar="menu-button"][data-active="true"]) ~ .sidebar-menu-badge {
    color: var(--sidebar-accent-foreground);
}

/* Hide when the sidebar is collapsed to icon mode */
:global([data-collapsible="icon"]) .sidebar-menu-badge {
    display: none;
}
</style>