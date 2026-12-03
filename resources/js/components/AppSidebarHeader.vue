<script setup lang="ts">
import Breadcrumbs from '@/components/Breadcrumbs.vue';
import { SidebarTrigger } from '@/components/ui/sidebar';
import type { BreadcrumbItem } from '@/types';

withDefaults(
    defineProps<{
        breadcrumbs?: BreadcrumbItem[];
    }>(),
    {
        breadcrumbs: () => [],
    },
);
</script>

<template>
    <header class="d-flex align-items-center flex-shrink-0 gap-2 app-header">
        <div class="d-flex align-items-center gap-2">
            <SidebarTrigger class="ms-n1" />

            <template v-if="breadcrumbs && breadcrumbs.length > 0">
                <Breadcrumbs :breadcrumbs="breadcrumbs" />
            </template>
        </div>
    </header>
</template>

<style scoped>
.app-header {
    height: 4rem;
    padding: 0 1.5rem;
    border-bottom: 1px solid var(--sidebar-border, var(--bs-border-color));
    transition: width 150ms linear, height 150ms linear;
}

/* Match the original Tailwind responsive padding */
@media (min-width: 768px) {
    .app-header {
        padding-left: 1rem;
        padding-right: 1rem;
    }
}

/* Match the sidebar collapsed-to-icon behavior */
:global(.group[data-collapsible="icon"] .app-header) {
    height: 3rem;
}
</style>