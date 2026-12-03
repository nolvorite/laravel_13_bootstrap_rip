
<script setup lang="ts">
import { computed } from 'vue';
import { Avatar, AvatarFallback, AvatarImage } from '@/components/ui/avatar';
import { useInitials } from '@/composables/useInitials';
import type { User } from '@/types';

type Props = {
    user: User;
    showEmail?: boolean;
};

const props = withDefaults(defineProps<Props>(), {
    showEmail: false,
});

const { getInitials } = useInitials();

const showAvatar = computed(
    () => props.user.avatar && props.user.avatar !== '',
);
</script>

<template>
    <Avatar class="user-avatar overflow-hidden rounded-3">
        <AvatarImage
            v-if="showAvatar"
            :src="user.avatar!"
            :alt="user.name"
        />
        <AvatarFallback class="bg-muted d-flex w-100 h-100 align-items-center justify-content-center rounded-3 text-body">
            {{ getInitials(user.name) }}
        </AvatarFallback>
    </Avatar>

    <div class="d-grid flex-grow-1 text-start user-info">
        <span class="text-truncate fw-medium">{{ user.name }}</span>
        <span
            v-if="showEmail"
            class="text-truncate small text-body-secondary"
        >
            {{ user.email }}
        </span>
    </div>
</template>

<style scoped>
.user-avatar {
    width: 2rem;
    height: 2rem;
    flex-shrink: 0;
    background-color: var(--sidebar-accent);
    color: var(--sidebar-accent-foreground);
}

.user-info {
    min-width: 0;
    line-height: 1.25;
}
</style>
