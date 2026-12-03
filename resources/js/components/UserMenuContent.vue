
<script setup lang="ts">
import { Link, router } from '@inertiajs/vue3';
import { LogOut, Settings } from '@lucide/vue';
import UserInfo from '@/components/UserInfo.vue';
import { logout } from '@/routes';
import { edit } from '@/routes/profile';
import type { User } from '@/types';

type Props = {
    user: User;
};

defineProps<Props>();

const handleLogout = () => {
    router.flushAll();
};
</script>

<template>
    <div class="user-dropdown-label">
        <div class="d-flex align-items-center gap-2 px-1 py-2 text-start small">
            <UserInfo :user="user" :show-email="true" />
        </div>
    </div>

    <div class="dropdown-divider"></div>

    <Link
        class="dropdown-item user-dropdown-item"
        :href="edit()"
        prefetch
    >
        <Settings class="me-2" />
        Settings
    </Link>

    <div class="dropdown-divider"></div>

    <Link
        class="dropdown-item user-dropdown-item"
        :href="logout()"
        @click="handleLogout"
        as="button"
        data-test="logout-button"
    >
        <LogOut class="me-2" />
        Log out
    </Link>
</template>

<style scoped>
.user-dropdown-label {
    padding: 0;
    font-weight: 400;
}

.user-dropdown-item {
    display: flex;
    width: 100%;
    align-items: center;
    padding: 0.5rem;
    border-radius: 0.375rem;
    color: var(--bs-body-color);
    background-color: transparent;
    font-size: 0.875rem;
    text-decoration: none;
}

.user-dropdown-item:hover,
.user-dropdown-item:focus {
    color: var(--accent-foreground);
    background-color: var(--accent);
}

.user-dropdown-item:active {
    color: var(--accent-foreground);
    background-color: var(--accent);
}

.user-dropdown-item :deep(svg) {
    width: 1rem;
    height: 1rem;
    flex-shrink: 0;
}

.user-dropdown-item:focus-visible {
    outline: 2px solid var(--ring);
    outline-offset: -2px;
}
</style>
