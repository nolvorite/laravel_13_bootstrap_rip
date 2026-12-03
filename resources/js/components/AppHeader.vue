<script setup lang="ts">
import { Link, usePage } from '@inertiajs/vue3';
import { BookOpen, Folder, LayoutGrid, Menu, Search } from '@lucide/vue';
import { computed } from 'vue';
import AppLogo from '@/components/AppLogo.vue';
import AppLogoIcon from '@/components/AppLogoIcon.vue';
import Breadcrumbs from '@/components/Breadcrumbs.vue';
import { Avatar, AvatarFallback, AvatarImage } from '@/components/ui/avatar';
import { Button } from '@/components/ui/button';
import {
    DropdownMenu,
    DropdownMenuContent,
    DropdownMenuTrigger,
} from '@/components/ui/dropdown-menu';
import {
    NavigationMenu,
    NavigationMenuItem,
    NavigationMenuList,
    navigationMenuTriggerStyle,
} from '@/components/ui/navigation-menu';
import {
    Sheet,
    SheetContent,
    SheetHeader,
    SheetTitle,
    SheetTrigger,
} from '@/components/ui/sheet';
import {
    Tooltip,
    TooltipContent,
    TooltipProvider,
    TooltipTrigger,
} from '@/components/ui/tooltip';
import UserMenuContent from '@/components/UserMenuContent.vue';
import { useCurrentUrl } from '@/composables/useCurrentUrl';
import { getInitials } from '@/composables/useInitials';
import { toUrl } from '@/lib/utils';
import { dashboard } from '@/routes';
import type { BreadcrumbItem, NavItem } from '@/types';

type Props = {
    breadcrumbs?: BreadcrumbItem[];
};

const props = withDefaults(defineProps<Props>(), {
    breadcrumbs: () => [],
});

const page = usePage();
const auth = computed(() => page.props.auth);
const { isCurrentUrl, whenCurrentUrl } = useCurrentUrl();

const activeItemStyles = 'app-nav-link-active';

const mainNavItems: NavItem[] = [
    {
        title: 'Dashboard',
        href: dashboard(),
        icon: LayoutGrid,
    },
];

const rightNavItems: NavItem[] = [
    {
        title: 'Repository',
        href: 'https://github.com/laravel/vue-starter-kit',
        icon: Folder,
    },
    {
        title: 'Documentation',
        href: 'https://laravel.com/docs/starter-kits#vue',
        icon: BookOpen,
    },
];
</script>

<template>
    <div>
        <div class="app-nav-border-bottom">
            <div class="app-nav-container d-flex align-items-center px-4">
                <!-- Mobile Menu -->
                <div class="d-lg-none">
                    <Sheet>
                        <SheetTrigger :as-child="true">
                            <Button
                                variant="ghost"
                                size="icon"
                                class="me-2 app-icon-button"
                            >
                                <Menu class="app-icon-20" />
                            </Button>
                        </SheetTrigger>
                        <SheetContent side="left" class="app-mobile-sheet p-4">
                            <SheetTitle class="sr-only"
                                >Navigation menu</SheetTitle
                            >
                            <SheetHeader class="d-flex justify-content-start text-start">
                                <AppLogoIcon
                                    class="app-logo-icon app-logo-icon-inverted"
                                />
                            </SheetHeader>
                            <div
                                class="d-flex flex-grow-1 flex-column justify-content-between gap-4 py-4 app-mobile-nav-body"
                            >
                                <nav class="app-mobile-nav-list">
                                    <Link
                                        v-for="item in mainNavItems"
                                        :key="item.title"
                                        :href="item.href"
                                        class="d-flex align-items-center gap-3 rounded-3 px-3 py-2 small fw-medium app-mobile-nav-link"
                                        :class="
                                            whenCurrentUrl(
                                                item.href,
                                                activeItemStyles,
                                            )
                                        "
                                    >
                                        <component
                                            v-if="item.icon"
                                            :is="item.icon"
                                            class="app-icon-20"
                                        />
                                        {{ item.title }}
                                    </Link>
                                </nav>
                                <div class="d-flex flex-column gap-4">
                                    <a
                                        v-for="item in rightNavItems"
                                        :key="item.title"
                                        :href="toUrl(item.href)"
                                        target="_blank"
                                        rel="noopener noreferrer"
                                        class="d-flex align-items-center gap-2 small fw-medium"
                                    >
                                        <component
                                            v-if="item.icon"
                                            :is="item.icon"
                                            class="app-icon-20"
                                        />
                                        <span>{{ item.title }}</span>
                                    </a>
                                </div>
                            </div>
                        </SheetContent>
                    </Sheet>
                </div>

                <Link :href="dashboard()" class="d-flex align-items-center gap-2">
                    <AppLogo />
                </Link>

                <!-- Desktop Menu -->
                <div class="d-none d-lg-flex h-100 flex-grow-1">
                    <NavigationMenu class="ms-5 d-flex h-100 align-items-stretch">
                        <NavigationMenuList
                            class="d-flex h-100 align-items-stretch gap-2"
                        >
                            <NavigationMenuItem
                                v-for="(item, index) in mainNavItems"
                                :key="index"
                                class="position-relative d-flex h-100 align-items-center"
                            >
                                <Link
                                    :class="[
                                        navigationMenuTriggerStyle(),
                                        whenCurrentUrl(
                                            item.href,
                                            activeItemStyles,
                                        ),
                                        'app-nav-trigger',
                                    ]"
                                    :href="item.href"
                                >
                                    <component
                                        v-if="item.icon"
                                        :is="item.icon"
                                        class="me-2 app-icon-16"
                                    />
                                    {{ item.title }}
                                </Link>
                                <div
                                    v-if="isCurrentUrl(item.href)"
                                    class="app-nav-indicator"
                                ></div>
                            </NavigationMenuItem>
                        </NavigationMenuList>
                    </NavigationMenu>
                </div>

                <div class="ms-auto d-flex align-items-center gap-2">
                    <div class="position-relative d-flex align-items-center gap-1">
                        <Button
                            variant="ghost"
                            size="icon"
                            class="app-icon-button"
                        >
                            <Search
                                class="app-icon-20 app-icon-muted"
                            />
                        </Button>

                        <div class="d-none d-lg-flex gap-1">
                            <template
                                v-for="item in rightNavItems"
                                :key="item.title"
                            >
                                <TooltipProvider :delay-duration="0">
                                    <Tooltip>
                                        <TooltipTrigger>
                                            <Button
                                                variant="ghost"
                                                size="icon"
                                                as-child
                                                class="app-icon-button"
                                            >
                                                <a
                                                    :href="toUrl(item.href)"
                                                    target="_blank"
                                                    rel="noopener noreferrer"
                                                >
                                                    <span class="sr-only">{{
                                                        item.title
                                                    }}</span>
                                                    <component
                                                        :is="item.icon"
                                                        class="app-icon-20 app-icon-muted"
                                                    />
                                                </a>
                                            </Button>
                                        </TooltipTrigger>
                                        <TooltipContent>
                                            <p>{{ item.title }}</p>
                                        </TooltipContent>
                                    </Tooltip>
                                </TooltipProvider>
                            </template>
                        </div>
                    </div>

                    <DropdownMenu>
                        <DropdownMenuTrigger :as-child="true">
                            <Button
                                variant="ghost"
                                size="icon"
                                class="position-relative rounded-circle p-1 app-avatar-trigger"
                            >
                                <Avatar
                                    class="app-avatar rounded-circle overflow-hidden"
                                >
                                    <AvatarImage
                                        v-if="auth.user.avatar"
                                        :src="auth.user.avatar"
                                        :alt="auth.user.name"
                                    />
                                    <AvatarFallback
                                        class="rounded-3 fw-semibold app-avatar-fallback"
                                    >
                                        {{ getInitials(auth.user?.name) }}
                                    </AvatarFallback>
                                </Avatar>
                            </Button>
                        </DropdownMenuTrigger>
                        
                        <DropdownMenuContent align="end" class="app-user-menu-width">
                            <UserMenuContent :user="auth.user" />
                        </DropdownMenuContent>
                    </DropdownMenu>
                </div>
            </div>
        </div>

        <div
            v-if="props.breadcrumbs.length > 1"
            class="d-flex w-100 app-breadcrumb-border"
        >
            <div
                class="app-breadcrumb-container d-flex w-100 align-items-center justify-content-start px-4 text-secondary"
            >
                <Breadcrumbs :breadcrumbs="breadcrumbs" />
            </div>
        </div>
    </div>
</template>

<style>
/* Bootstrap 5 equivalents for layout and theme values not covered by utilities. */
.app-nav-border-bottom,
.app-breadcrumb-border {
    border-bottom: 1px solid var(--sidebar-border, var(--bs-border-color));
}

.app-nav-container,
.app-breadcrumb-container {
    width: 100%;
    max-width: 1280px;
    margin-left: auto;
    margin-right: auto;
}

.app-nav-container {
    height: 4rem;
}

.app-mobile-sheet {
    width: 300px;
    max-width: 85vw;
}

.app-mobile-nav-body {
    height: 100%;
    min-height: 0;
}

.app-mobile-nav-list {
    margin-left: -0.75rem;
    margin-right: -0.75rem;
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
}

.app-mobile-nav-link {
    color: var(--bs-body-color);
    text-decoration: none;
    transition: background-color 150ms ease, color 150ms ease;
}

.app-mobile-nav-link:hover {
    background-color: var(--bs-tertiary-bg);
}

.app-nav-link-active {
    color: var(--bs-emphasis-color) !important;
    background-color: var(--bs-secondary-bg);
}

.app-nav-trigger {
    height: 2.25rem;
    padding-left: 0.75rem;
    padding-right: 0.75rem;
    cursor: pointer;
}

.app-nav-indicator {
    position: absolute;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 2px;
    transform: translateY(1px);
    background-color: var(--bs-emphasis-color);
}

.app-icon-button {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 2.25rem;
    height: 2.25rem;
    padding: 0;
    cursor: pointer;
}

.app-icon-20 {
    width: 1.25rem;
    height: 1.25rem;
}

.app-icon-16 {
    width: 1rem;
    height: 1rem;
}

.app-icon-muted {
    opacity: 0.8;
    transition: opacity 150ms ease;
}

.app-icon-button:hover .app-icon-muted {
    opacity: 1;
}

.app-avatar-trigger {
    width: 2.5rem;
    height: 2.5rem;
    display: inline-flex;
    align-items: center;
    justify-content: center;
}

.app-avatar {
    width: 2rem;
    height: 2rem;
    display: inline-flex;
}

.app-avatar-fallback {
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--bs-emphasis-color);
    background-color: var(--bs-secondary-bg);
}

.app-logo-icon {
    width: 1.5rem;
    height: 1.5rem;
    fill: currentColor;
    color:var(--background);
}

.app-logo-icon-inverted {
    color: #000;
}

.app-breadcrumb-container {
    height: 3rem;
    color: var(--bs-secondary-color);
}

@media (prefers-color-scheme: dark) {
    [data-bs-theme="dark"] .app-logo-icon-inverted,
    [data-bs-theme="dark"] .app-logo-icon-inverted * {
        color: #fff;
    }
}

[data-bs-theme="dark"] .app-logo-icon-inverted {
    color: #fff;
}

.app-avatar-trigger:focus-within {
    outline: 2px solid var(--bs-primary);
    outline-offset: 2px;
}

.app-user-menu-width {
    width: 14rem;
}
</style>

