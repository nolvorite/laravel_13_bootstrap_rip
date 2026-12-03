<script setup lang="ts">
import type { PrimitiveProps } from 'reka-ui';
import type { HTMLAttributes } from 'vue';
import { Primitive } from 'reka-ui';

const props = withDefaults(defineProps<PrimitiveProps & {
    showOnHover?: boolean;
    class?: HTMLAttributes['class'];
}>(), {
    as: 'button',
});
</script>

<template>
    <Primitive
        data-slot="sidebar-menu-action"
        data-sidebar="menu-action"
        :data-show-on-hover="showOnHover"
        :class="['sidebar-menu-action position-absolute d-flex align-items-center justify-content-center', props.class]"
        :as="as"
        :as-child="asChild"
    >
        <slot />
    </Primitive>
</template>

<style scoped>
.sidebar-menu-action {
    top: 0.375rem;
    right: 0.25rem;
    width: 1.25rem;
    aspect-ratio: 1;
    padding: 0;
    border: 0;
    border-radius: var(--bs-border-radius);
    outline: none;
    color: var(--sidebar-foreground);
    background: transparent;
    transition: transform 150ms ease, background-color 150ms ease, color 150ms ease, opacity 150ms ease;
}

.sidebar-menu-action:hover,
.sidebar-menu-action[data-state="open"] {
    color: var(--sidebar-accent-foreground);
    background-color: var(--sidebar-accent);
}

.sidebar-menu-action:focus-visible {
    outline: 2px solid var(--sidebar-ring);
    outline-offset: 2px;
}

.sidebar-menu-action :deep(svg) {
    width: 1rem;
    height: 1rem;
    flex-shrink: 0;
}

/* Larger clickable area on touch devices */
.sidebar-menu-action::after {
    content: '';
    position: absolute;
    inset: -0.5rem;
}

@media (min-width: 768px) {
    .sidebar-menu-action::after {
        display: none;
    }
}

/* Match the vertical position to the menu button size */
:global([data-sidebar="menu-button"][data-size="sm"]) ~ .sidebar-menu-action {
    top: 0.25rem;
}

:global([data-sidebar="menu-button"][data-size="default"]) ~ .sidebar-menu-action {
    top: 0.375rem;
}

:global([data-sidebar="menu-button"][data-size="lg"]) ~ .sidebar-menu-action {
    top: 0.625rem;
}

/* Match the menu button hover/active text color */
:global([data-sidebar="menu-button"]:hover) ~ .sidebar-menu-action,
:global([data-sidebar="menu-button"][data-active="true"]) ~ .sidebar-menu-action {
    color: var(--sidebar-accent-foreground);
}

/* Hide when collapsed to icon mode */
:global([data-collapsible="icon"]) .sidebar-menu-action {
    display: none;
}

/* Show-on-hover behavior */
.sidebar-menu-action[data-show-on-hover="true"] {
    opacity: 0;
}

:global([data-sidebar="menu-item"]:hover) .sidebar-menu-action[data-show-on-hover="true"],
:global([data-sidebar="menu-item"]:focus-within) .sidebar-menu-action[data-show-on-hover="true"],
.sidebar-menu-action[data-show-on-hover="true"][data-state="open"] {
    opacity: 1;
}

@media (max-width: 767.98px) {
    .sidebar-menu-action[data-show-on-hover="true"] {
        opacity: 1;
    }
}
</style>