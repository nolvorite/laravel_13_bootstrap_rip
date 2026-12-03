<script setup lang="ts">
import { useId } from 'vue';

const patternId = `pattern-${useId()}`;
</script>

<template>
    <svg
        class="position-absolute top-0 start-0 w-100 h-100 pattern-overlay"
        fill="none"
        aria-hidden="true"
    >
        <defs>
            <pattern
                :id="patternId"
                x="0"
                y="0"
                width="8"
                height="8"
                patternUnits="userSpaceOnUse"
            >
                <path
                    d="M-1 5L5 -1M3 9L8.5 3.5"
                    stroke-width="0.5"
                />
            </pattern>
        </defs>

        <rect
            stroke="none"
            :fill="`url(#${patternId})`"
            width="100%"
            height="100%"
        />
    </svg>
</template>

<style scoped>
.pattern-overlay {
    stroke: rgba(23, 23, 23, 0.2);
}

:global([data-bs-theme="dark"]) .pattern-overlay {
    stroke: rgba(245, 245, 245, 0.2);
}
</style>