<script setup lang="ts">
import type { HTMLAttributes } from 'vue';
import { PanelLeftClose, PanelLeftOpen } from '@lucide/vue';
import { Button } from '@/components/ui/button';
import { useSidebar } from './utils';

const props = defineProps<{
    class?: HTMLAttributes['class'];
}>();

const { isMobile, state, toggleSidebar } = useSidebar();
</script>

<template>
    <Button
        data-sidebar="trigger"
        data-slot="sidebar-trigger"
        variant="ghost"
        size="icon"
        :class="['sidebar-trigger-btn btn p-0', props.class]"
        @click="toggleSidebar"
    >
        <PanelLeftOpen v-if="isMobile || state === 'collapsed'" />
        <PanelLeftClose v-else />
        <span class="visually-hidden">Toggle sidebar</span>
    </Button>
</template>

<style scoped>
.sidebar-trigger-btn {
    width: 1.75rem;
    height: 1.75rem;
}
</style>