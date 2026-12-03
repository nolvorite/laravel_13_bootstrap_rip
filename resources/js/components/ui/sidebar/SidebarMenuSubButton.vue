<script setup lang="ts">
import type { PrimitiveProps } from 'reka-ui';
import type { HTMLAttributes } from 'vue';
import { Primitive } from 'reka-ui';

const props = withDefaults(defineProps<PrimitiveProps & {
    size?: 'sm' | 'md';
    isActive?: boolean;
    class?: HTMLAttributes['class'];
}>(), {
    as: 'a',
    size: 'md',
});
</script>

<template>
    <Primitive
        data-slot="sidebar-menu-sub-button"
        data-sidebar="menu-sub-button"
        :as="as"
        :as-child="asChild"
        :data-size="size"
        :data-active="isActive"
        :class="['sidebar-menu-sub-button d-flex align-items-center gap-2 overflow-hidden rounded-2 px-2', props.class]"
    >
        <slot />
    </Primitive>
</template>

<style scoped>
.sidebar-menu-sub-button {
    height: 1.75rem;
    min-width: 0;
    transform: translateX(-1px);
    border: 0;
    outline: none;
    color: var(--sidebar-foreground);
    background: transparent;
    text-decoration: none;
    white-space: nowrap;
    font-size: 0.875rem;
    line-height: 1.25rem;
    transition: background-color 150ms ease, color 150ms ease;
}

.sidebar-menu-sub-button[data-size="sm"] {
    font-size: 0.75rem;
}

.sidebar-menu-sub-button:hover,
.sidebar-menu-sub-button:active,
.sidebar-menu-sub-button[data-active="true"] {
    color: var(--sidebar-accent-foreground);
    background-color: var(--sidebar-accent);
}

.sidebar-menu-sub-button:focus-visible {
    outline: 2px solid var(--sidebar-ring);
    outline-offset: 2px;
}

.sidebar-menu-sub-button:disabled,
.sidebar-menu-sub-button[aria-disabled="true"] {
    pointer-events: none;
    opacity: 0.5;
}

.sidebar-menu-sub-button :deep(svg) {
    width: 1rem;
    height: 1rem;
    flex-shrink: 0;
    color: var(--sidebar-accent-foreground);
}

.sidebar-menu-sub-button :deep(span:last-child) {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

:global([data-collapsible="icon"]) .sidebar-menu-sub-button {
    display: none !important;
}
</style>