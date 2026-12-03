<script setup lang="ts">
import type { HTMLAttributes } from 'vue';

const props = defineProps<{
    class?: HTMLAttributes['class'];
}>();
</script>

<template>
    <div
        data-slot="sidebar-group"
        data-sidebar="group"
        :class="['sidebar-group position-relative d-flex flex-column w-100 p-2', props.class]"
    >
        <slot />
    </div>
</template>

<style scoped>
.sidebar-group {
    min-width: 0;
}
</style>