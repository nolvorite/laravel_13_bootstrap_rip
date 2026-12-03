
<script setup lang="ts">
import { usePage } from '@inertiajs/vue3';
import { ChevronsUpDown } from '@lucide/vue';
import { computed } from 'vue';
import {
    SidebarMenu,
    SidebarMenuButton,
    SidebarMenuItem,
    useSidebar,
} from '@/components/ui/sidebar';
import UserInfo from '@/components/UserInfo.vue';
import UserMenuContent from '@/components/UserMenuContent.vue';

const page = usePage();
const user = computed(() => page.props.auth.user);
const { isMobile, state } = useSidebar();
</script>

<template>
    <SidebarMenu>
        <SidebarMenuItem>
            <div class="dropdown nav-user-dropdown">
                <SidebarMenuButton
                    size="lg"
                    class="nav-user-trigger"
                    data-bs-toggle="dropdown"
                    data-bs-auto-close="true"
                    aria-expanded="false"
                    data-test="sidebar-menu-button"
                >
                    <UserInfo :user="user" />
                    <ChevronsUpDown class="ms-auto nav-user-chevron" />
                </SidebarMenuButton>

                <div
                    class="dropdown-menu nav-user-menu rounded-3"
                    :class="{
                        'dropdown-menu-start': !isMobile && state === 'collapsed',
                        'dropdown-menu-end': isMobile || state !== 'collapsed',
                    }"
                >
                    <UserMenuContent :user="user" />
                </div>
            </div>
        </SidebarMenuItem>
    </SidebarMenu>
</template>

<style scoped>
.nav-user-dropdown {
    width: 100%;
}

.nav-user-trigger {
    width: 100%;
}

.nav-user-chevron {
    width: 1rem;
    height: 1rem;
    flex-shrink: 0;
}

.nav-user-menu {
    width: var(--nav-user-menu-width, 14rem);
    min-width: 14rem;
    padding: 0.25rem;
    border: 1px solid var(--sidebar-border);
    background-color: var(--bs-body-bg);
    color: var(--bs-body-color);
    box-shadow: var(--bs-box-shadow);
    font-size: 0.875rem;
}

/* Keep the menu aligned with the trigger */
.nav-user-menu[data-bs-popper] {
    margin-top: 0.25rem;
}

/* Collapsed sidebar: open menu to the right */
.nav-user-dropdown .dropdown-menu-start {
    left: 100% !important;
    right: auto !important;
    top: 0 !important;
    margin-top: 0 !important;
    margin-left: 0.25rem !important;
    transform: none !important;
}
</style>
