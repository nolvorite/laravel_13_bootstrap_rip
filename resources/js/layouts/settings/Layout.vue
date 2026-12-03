
<script setup lang="ts">
import { Link } from '@inertiajs/vue3';
import Heading from '@/components/Heading.vue';
import { useCurrentUrl } from '@/composables/useCurrentUrl';
import { toUrl } from '@/lib/utils';
import { edit as editAppearance } from '@/routes/appearance';
import { edit as editProfile } from '@/routes/profile';
import { edit as editSecurity } from '@/routes/security';
import type { NavItem } from '@/types';

const sidebarNavItems: NavItem[] = [
    {
        title: 'Profile',
        href: editProfile(),
    },
    {
        title: 'Security',
        href: editSecurity(),
    },
    {
        title: 'Appearance',
        href: editAppearance(),
    },
];

const { isCurrentOrParentUrl } = useCurrentUrl();
</script>

<template>
    <div class="settings-page px-4 py-4 py-lg-5">
        <Heading
            title="Settings"
            description="Manage your profile and account settings"
        />

        <div class="row g-4 g-lg-5 mt-2">
            <!-- Settings navigation -->
            <aside class="col-12 col-lg-3 col-xl-2">
                <nav
                    class="nav nav-pills flex-row flex-lg-column settings-nav"
                    aria-label="Settings"
                >
                    <Link
                        v-for="item in sidebarNavItems"
                        :key="toUrl(item.href)"
                        :href="item.href"
                        class="nav-link settings-nav-link"
                        :class="{
                            active: isCurrentOrParentUrl(item.href),
                        }"
                        :aria-current="
                            isCurrentOrParentUrl(item.href) ? 'page' : undefined
                        "
                    >
                        {{ item.title }}
                    </Link>
                </nav>
            </aside>

            <!-- Settings content -->
            <main class="col-12 col-lg-9 col-xl-10">
                <div class="settings-content">
                    <section class="settings-section">
                        <slot />
                    </section>
                </div>
            </main>
        </div>
    </div>
</template>

<style scoped>
.settings-page {
    width: 100%;
}

.settings-nav {
    gap: 0.375rem;
}

.settings-nav-link {
    padding: 0.625rem 0.875rem;
    border-radius: var(--bs-nav-pills-border-radius);
    color: var(--bs-body-color);
    font-size: 0.9375rem;
    text-decoration: none;
    transition:
        color 0.15s ease-in-out,
        background-color 0.15s ease-in-out;
}

.settings-nav-link:hover:not(.active) {
    color: var(--bs-emphasis-color);
    background-color: var(--bs-tertiary-bg);
}

.settings-nav-link.active {
    color: var(--bs-nav-pills-link-active-color);
    background-color: var(--bs-nav-pills-link-active-bg);
}

.settings-content {
    width: 100%;
    max-width: 48rem;
}

.settings-section {
    width: 100%;
}
</style>
