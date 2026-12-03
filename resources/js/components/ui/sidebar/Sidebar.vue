
<script setup lang="ts">
import type { SidebarProps } from '.';
import { Sheet, SheetContent } from '@/components/ui/sheet';
import SheetDescription from '@/components/ui/sheet/SheetDescription.vue';
import SheetHeader from '@/components/ui/sheet/SheetHeader.vue';
import SheetTitle from '@/components/ui/sheet/SheetTitle.vue';
import { SIDEBAR_WIDTH_MOBILE, useSidebar } from './utils';

defineOptions({
    inheritAttrs: false,
});

const props = withDefaults(defineProps<SidebarProps>(), {
    side: 'left',
    variant: 'sidebar',
    collapsible: 'offcanvas',
});

const { isMobile, state, openMobile, setOpenMobile } = useSidebar();
</script>

<template>
    <!-- Non-collapsible sidebar -->
    <div
        v-if="collapsible === 'none'"
        data-slot="sidebar"
        :class="['d-flex flex-column h-100 sidebar-no-collapse', props.class]"
        v-bind="$attrs"
    >
        <slot />
    </div>

    <!-- Mobile sidebar -->
    <Sheet
        v-else-if="isMobile"
        :open="openMobile"
        v-bind="$attrs"
        @update:open="setOpenMobile"
    >
        <SheetContent
            data-sidebar="sidebar"
            data-slot="sidebar"
            data-mobile="true"
            :side="side"
            class="sidebar-mobile-content p-0"
            :style="{
                '--sidebar-width': SIDEBAR_WIDTH_MOBILE,
            }"
        >
            <SheetHeader class="visually-hidden">
                <SheetTitle>Sidebar</SheetTitle>
                <SheetDescription>
                    Displays the mobile sidebar.
                </SheetDescription>
            </SheetHeader>

            <div class="d-flex flex-column w-100 h-100">
                <slot />
            </div>
        </SheetContent>
    </Sheet>

    <!-- Desktop sidebar -->
    <div
        v-else
        class="sidebar-root d-none d-md-block"
        data-slot="sidebar"
        :data-state="state"
        :data-collapsible="state === 'collapsed' ? collapsible : ''"
        :data-variant="variant"
        :data-side="side"
    >
        <!-- Sidebar layout spacer -->
        <div class="sidebar-gap"></div>

        <!-- Actual sidebar -->
        <div
            :class="['sidebar-container', props.class]"
            v-bind="$attrs"
        >
            <div data-sidebar="sidebar" class="sidebar-inner">
                <slot />
            </div>
        </div>
    </div>
</template>

<style scoped>
/* Sidebar colors */
.sidebar-no-collapse,
.sidebar-mobile-content,
.sidebar-inner {
    background-color: var(--sidebar);
    color: var(--sidebar-foreground);
}

/* Non-collapsible sidebar */
.sidebar-no-collapse {
    width: var(--sidebar-width);
}

/* Mobile sidebar */
.sidebar-mobile-content {
    width: var(--sidebar-width);
}

/* Hide the Sheet close button, matching the original Tailwind behavior */
.sidebar-mobile-content :deep(> button) {
    display: none;
}

/* Desktop sidebar root */
.sidebar-root {
    color: var(--sidebar-foreground);
}

/* Sidebar layout spacer */
.sidebar-gap {
    position: relative;
    width: var(--sidebar-width);
    background: transparent;
    transition: width 200ms linear;
}

/* Actual sidebar container */
.sidebar-container {
    position: fixed;
    top: 0;
    bottom: 0;
    z-index: 10;
    display: none;
    height: 100vh;
    height: 100svh;
    width: var(--sidebar-width);
    transition:
        left 200ms linear,
        right 200ms linear,
        width 200ms linear;
}

@media (min-width: 768px) {
    .sidebar-container {
        display: flex;
    }
}

/* Sidebar positioning */
.sidebar-root[data-side="left"] .sidebar-container {
    left: 0;
}

.sidebar-root[data-side="right"] .sidebar-container {
    right: 0;
}

/* Offcanvas behavior */
.sidebar-root[data-collapsible="offcanvas"][data-side="left"] .sidebar-container {
    left: calc(var(--sidebar-width) * -1);
}

.sidebar-root[data-collapsible="offcanvas"][data-side="right"] .sidebar-container {
    right: calc(var(--sidebar-width) * -1);
}

.sidebar-root[data-collapsible="offcanvas"] .sidebar-gap {
    width: 0;
}

/* Collapsed icon sidebar */
.sidebar-root[data-collapsible="icon"] .sidebar-gap,
.sidebar-root[data-collapsible="icon"] .sidebar-container {
    width: var(--sidebar-width-icon);
}

/* Floating and inset variants */
.sidebar-root[data-variant="floating"] .sidebar-container,
.sidebar-root[data-variant="inset"] .sidebar-container {
    padding: 0.5rem;
}

.sidebar-root[data-variant="floating"][data-collapsible="icon"] .sidebar-gap,
.sidebar-root[data-variant="inset"][data-collapsible="icon"] .sidebar-gap {
    width: calc(var(--sidebar-width-icon) + 1rem);
}

.sidebar-root[data-variant="floating"][data-collapsible="icon"] .sidebar-container,
.sidebar-root[data-variant="inset"][data-collapsible="icon"] .sidebar-container {
    width: calc(var(--sidebar-width-icon) + 1rem + 2px);
}

/* Sidebar borders */
.sidebar-root[data-variant="sidebar"][data-side="left"] .sidebar-container {
    border-right: 1px solid var(--sidebar-border);
}

.sidebar-root[data-variant="sidebar"][data-side="right"] .sidebar-container {
    border-left: 1px solid var(--sidebar-border);
}

/* Inner sidebar */
.sidebar-inner {
    display: flex;
    flex-direction: column;
    width: 100%;
    height: 100%;
}

/* Floating sidebar appearance */
.sidebar-root[data-variant="floating"] .sidebar-inner {
    border: 1px solid var(--sidebar-border);
    border-radius: 0.5rem;
    box-shadow: var(--bs-box-shadow-sm);
}
</style>
