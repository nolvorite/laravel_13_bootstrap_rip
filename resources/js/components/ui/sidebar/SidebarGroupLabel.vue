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
        data-slot="sidebar-group-label"
        data-sidebar="group-label"
        :as="as"
        :as-child="asChild"
        :class="['sidebar-group-label d-flex align-items-center flex-shrink-0 rounded-2 px-2', props.class]"
    >
        <slot />
    </Primitive>
</template>

<style scoped>
.sidebar-group-label {
    height: 2rem;
    color: color-mix(in srgb, var(--sidebar-foreground) 70%, transparent);
    font-size: 0.75rem;
    font-weight: 500;
    line-height: 1rem;
    outline: none;
    transition: margin 200ms linear, opacity 200ms linear;
}

.sidebar-group-label:focus-visible {
    outline: 2px solid var(--sidebar-ring);
    outline-offset: 2px;
}

.sidebar-group-label :deep(svg) {
    width: 1rem;
    height: 1rem;
    flex-shrink: 0;
}

/* Hide the label when the sidebar is collapsed to icon mode */
:global([data-collapsible="icon"]) .sidebar-group-label {
    margin-top: -2rem;
    opacity: 0;
}
</style>