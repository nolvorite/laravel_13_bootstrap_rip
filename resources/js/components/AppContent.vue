<script setup lang="ts">
import { computed } from 'vue';
import { SidebarInset } from '@/components/ui/sidebar';
import type { AppVariant } from '@/types';

type Props = {
    variant?: AppVariant;
    class?: string;
};

const props = withDefaults(defineProps<Props>(), {
    variant: 'sidebar',
});

const className = computed(() => props.class);
</script>

<template>
    <SidebarInset v-if="props.variant === 'sidebar'" :class="className">
        <slot />
    </SidebarInset>

    <main
        v-else
        class="container-fluid d-flex flex-column flex-grow-1 gap-4 w-100 app-main-content"
        :class="className"
    >
        <slot />
    </main>
</template>

<style scoped>
.app-main-content {
    max-width: 80rem;
    height: 100%;
    margin-left: auto;
    margin-right: auto;
    border-radius: 0.75rem;
}
</style>