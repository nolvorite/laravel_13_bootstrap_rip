<script setup lang="ts">
import type { HTMLAttributes } from 'vue';
import { useSidebar } from './utils';

const props = defineProps<{
    class?: HTMLAttributes['class'];
}>();

const { toggleSidebar } = useSidebar();
</script>

<template>
    <button
        data-sidebar="rail"
        data-slot="sidebar-rail"
        aria-label="Toggle Sidebar"
        :tabindex="-1"
        title="Toggle Sidebar"
        :class="['sidebar-rail position-absolute top-0 bottom-0 d-none d-sm-flex', props.class]"
        @click="toggleSidebar"
    >
        <slot />
    </button>
</template>

<style scoped>
.sidebar-rail {
    z-index: 20;
    width: 1rem;
    transform: translateX(-50%);
    transition: all 150ms linear;
    border: 0;
    padding: 0;
    background: transparent;
}

/* Vertical divider */
.sidebar-rail::after {
    content: "";
    position: absolute;
    top: 0;
    bottom: 0;
    left: 50%;
    width: 2px;
    background: transparent;
    transition: background-color 150ms linear;
}

/* Divider hover */
.sidebar-rail:hover::after {
    background-color: var(--sidebar-border);
}

/* Sidebar on the left */
:global([data-side="left"]) .sidebar-rail {
    right: -1rem;
    cursor: w-resize;
}

/* Sidebar on the right */
:global([data-side="right"]) .sidebar-rail {
    left: 0;
    cursor: e-resize;
}

/* Collapsed sidebar cursor adjustments */
:global([data-side="left"][data-state="collapsed"]) .sidebar-rail {
    cursor: e-resize;
}

:global([data-side="right"][data-state="collapsed"]) .sidebar-rail {
    cursor: w-resize;
}

/* Offcanvas behavior */
:global([data-collapsible="offcanvas"]) .sidebar-rail {
    transform: translateX(0);
}

:global([data-collapsible="offcanvas"]) .sidebar-rail::after {
    left: 100%;
}

/* Left offcanvas sidebar */
:global([data-side="left"][data-collapsible="offcanvas"]) .sidebar-rail {
    right: -0.5rem;
}

/* Right offcanvas sidebar */
:global([data-side="right"][data-collapsible="offcanvas"]) .sidebar-rail {
    left: -0.5rem;
}

/* Hover background for offcanvas */
:global([data-collapsible="offcanvas"]) .sidebar-rail:hover {
    background-color: var(--sidebar);
}
</style>