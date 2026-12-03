<script setup lang="ts">
import { usePage } from '@inertiajs/vue3';
import AppLogoIcon from '@/components/AppLogoIcon.vue';

const name = usePage().props.name;
</script>

<template>
    <div class="d-flex align-items-center justify-content-center rounded-2 app-logo-mark">
        <AppLogoIcon class="app-logo-icon" />
    </div>

    <div class="ms-1 d-grid flex-grow-1 text-start small">
        <span class="mb-1 text-truncate app-brand-name">
            {{ name }}
        </span>
    </div>
</template>

<style scoped>
.app-logo-mark {
    width: 2rem;
    height: 2rem;
    aspect-ratio: 1;
    background: var(--foreground);
    color:var(--background);
}

.app-logo-icon {
    width: 1.25rem;
    height: 1.25rem;
    fill: currentColor;
    color: var(--background);
}

:global([data-bs-theme="dark"]) .app-logo-icon {
    color: var(--background);
}

.app-brand-name {
    font-weight: 600;
    line-height: 1.25;
}
</style>