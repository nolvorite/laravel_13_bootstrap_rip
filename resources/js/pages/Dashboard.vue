
<script setup lang="ts">
import { Head } from '@inertiajs/vue3';
import PlaceholderPattern from '@/components/PlaceholderPattern.vue';
import { dashboard } from '@/routes';

defineOptions({
    layout: {
        breadcrumbs: [
            {
                title: 'Dashboard',
                href: dashboard(),
            },
        ],
    },
});
</script>

<template>
    <Head title="Dashboard" />

    <div class="d-flex flex-column flex-grow-1 gap-4 overflow-x-auto rounded-4 p-4">
        <div class="row g-4">
            <div class="col-12 col-md-4" v-for="n in 3" :key="n">
                <div class="dashboard-placeholder position-relative overflow-hidden rounded-4 border">
                    <PlaceholderPattern />
                </div>
            </div>
        </div>

        <div class="dashboard-main-placeholder position-relative flex-grow-1 overflow-hidden rounded-4 border">
            <PlaceholderPattern />
        </div>
    </div>
</template>

<style scoped>


.dashboard-placeholder {
    aspect-ratio: 16 / 9;
    border-color: color-mix(in srgb, var(--sidebar-border) 70%, transparent) !important;
}

.dashboard-main-placeholder {
    min-height: 100vh;
    border-color: color-mix(in srgb, var(--sidebar-border) 70%, transparent) !important;
}

@media (min-width: 768px) {
    .dashboard-main-placeholder {
        min-height: 0;
    }
}
</style>
