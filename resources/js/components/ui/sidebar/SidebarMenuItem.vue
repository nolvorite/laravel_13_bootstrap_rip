<script setup lang="ts">
import type { HTMLAttributes } from 'vue';

const props = defineProps<{
    class?: HTMLAttributes['class'];
}>();
</script>

<template>
    <li
        data-slot="sidebar-menu-item"
        data-sidebar="menu-item"
        :class="['sidebar-menu-item position-relative', props.class]"
    >
        <slot />
    </li>
</template>

<style scoped>
.sidebar-menu-item {
    /* Replaces Tailwind's group/menu-item marker */
}
</style>