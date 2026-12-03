<script setup lang="ts">
import type { HTMLAttributes } from 'vue';
import { computed } from 'vue';
import { Skeleton } from '@/components/ui/skeleton';

const props = defineProps<{
    showIcon?: boolean;
    class?: HTMLAttributes['class'];
}>();

const width = computed(() => {
    return `${Math.floor(Math.random() * 40) + 50}%`;
});
</script>

<template>
    <div
        data-slot="sidebar-menu-skeleton"
        data-sidebar="menu-skeleton"
        :class="['sidebar-menu-skeleton d-flex align-items-center gap-2 rounded-2 px-2', props.class]"
    >
        <Skeleton
            v-if="showIcon"
            class="sidebar-menu-skeleton-icon rounded-2"
            data-sidebar="menu-skeleton-icon"
        />

        <Skeleton
            class="sidebar-menu-skeleton-text flex-grow-1"
            data-sidebar="menu-skeleton-text"
            :style="{ '--skeleton-width': width }"
        />
    </div>
</template>

<style scoped>
.sidebar-menu-skeleton {
    height: 2rem;
}

.sidebar-menu-skeleton-icon {
    width: 1rem;
    height: 1rem;
    flex-shrink: 0;
}

.sidebar-menu-skeleton-text {
    width: 100%;
    max-width: var(--skeleton-width);
    height: 1rem;
}
</style>