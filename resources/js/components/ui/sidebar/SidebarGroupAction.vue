<script setup lang="ts">
import type { PrimitiveProps } from 'reka-ui';
import type { HTMLAttributes } from 'vue';
import { Primitive } from 'reka-ui';

const props = defineProps<PrimitiveProps & {
    class?: HTMLAttributes['class'];
}>();
</script>

<template>
    <Primitive
        data-slot="sidebar-group-action"
        data-sidebar="group-action"
        :as="as"
        :as-child="asChild"
        :class="['sidebar-group-action position-absolute d-flex align-items-center justify-content-center', props.class]"
    >
        <slot />
    </Primitive>
</template>

<style scoped>
.sidebar-group-action {
    top: 0.875rem;
    right: 0.75rem;
    width: 1.25rem;
    aspect-ratio: 1;
    padding: 0;
    border: 0;
    border-radius: var(--bs-border-radius);
    outline: none;
    color: var(--sidebar-foreground);
    background: transparent;
    transition: transform 150ms ease, background-color 150ms ease, color 150ms ease;
}

.sidebar-group-action:hover {
    color: var(--sidebar-accent-foreground);
    background-color: var(--sidebar-accent);
}

.sidebar-group-action:focus-visible {
    outline: 2px solid var(--sidebar-ring);
    outline-offset: 2px;
}

.sidebar-group-action :deep(svg) {
    width: 1rem;
    height: 1rem;
    flex-shrink: 0;
}

/* Expand the clickable area on smaller screens */
.sidebar-group-action::after {
    content: '';
    position: absolute;
    inset: -0.5rem;
}

@media (min-width: 768px) {
    .sidebar-group-action::after {
        display: none;
    }
}

/* Hide the action when the sidebar is collapsed to icon mode */
:global([data-collapsible="icon"]) .sidebar-group-action {
    display: none;
}
</style>