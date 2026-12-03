<script setup lang="ts">
import type { HTMLAttributes } from 'vue';

const props = defineProps<{
    class?: HTMLAttributes['class'];
}>();
</script>

<template>
    <main
        data-slot="sidebar-inset"
        :class="['sidebar-inset position-relative d-flex flex-column flex-grow-1 w-100', props.class]"
    >
        <slot />
    </main>
</template>

<style scoped>
.sidebar-inset {
    background-color: var(--bs-body-bg);
}

@media (min-width: 768px) {
    :global([data-variant="inset"]) .sidebar-inset {
        margin: 0.5rem;
        margin-left: 0;
        border-radius: 0.75rem;
        box-shadow: var(--bs-box-shadow-sm);
    }

    :global([data-variant="inset"][data-state="collapsed"]) ~ .sidebar-inset {
        margin-left: 0.5rem;
    }
}
</style>