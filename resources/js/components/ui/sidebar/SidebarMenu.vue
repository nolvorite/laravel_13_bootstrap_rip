<script setup lang="ts">
import type { HTMLAttributes } from 'vue';

const props = defineProps<{
    class?: HTMLAttributes['class'];
}>();
</script>

<template>
    <ul
        data-slot="sidebar-menu"
        data-sidebar="menu"
        :class="['d-flex flex-column w-100 gap-1 list-unstyled m-0 p-0', props.class]"
    >
        <slot />
    </ul>
</template>