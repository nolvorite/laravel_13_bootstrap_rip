
<script setup lang="ts">
import { Form, Head, usePage, Link } from '@inertiajs/vue3';
import { computed } from 'vue';
import ProfileController from '@/actions/App/Http/Controllers/Settings/ProfileController';
import DeleteUser from '@/components/DeleteUser.vue';
import Heading from '@/components/Heading.vue';
import InputError from '@/components/InputError.vue';
import { edit } from '@/routes/profile';
import { send } from '@/routes/verification';

defineOptions({
    layout: {
        breadcrumbs: [
            {
                title: 'Profile settings',
                href: edit(),
            },
        ],
    },
});

const page = usePage();
const user = computed(() => page.props.auth.user);
</script>

<template>
    <Head title="Profile settings" />

    <h1 class="visually-hidden">Profile settings</h1>

    <div class="d-flex flex-column gap-4">
        <Heading
            variant="small"
            title="Profile"
            description="Update your name and email address"
        />

        <Form
            v-bind="ProfileController.update.form()"
            class="d-flex flex-column gap-4"
            v-slot="{ errors, processing }"
        >
            <!-- Name -->
            <div class="d-flex flex-column gap-2">
                <label for="name" class="form-label mb-0">
                    Name
                </label>

                <input
                    id="name"
                    class="form-control"
                    name="name"
                    :value="user.name"
                    required
                    autocomplete="name"
                    placeholder="Full name"
                />

                <InputError :message="errors.name" />
            </div>

            <!-- Email -->
            <div class="d-flex flex-column gap-2">
                <label for="email" class="form-label mb-0">
                    Email address
                </label>

                <input
                    id="email"
                    type="email"
                    class="form-control"
                    name="email"
                    :value="user.email"
                    required
                    autocomplete="username"
                    placeholder="Email address"
                />

                <InputError :message="errors.email" />
            </div>

            <!-- Email verification -->
            <div v-if="page.props.mustVerifyEmail && !user.email_verified_at">
                <p class="small text-body-secondary mb-0">
                    Your email address is unverified.

                    <Link
                        :href="send()"
                        as="button"
                        class="btn btn-link p-0 text-body text-decoration-underline"
                    >
                        Click here to re-send the verification email.
                    </Link>
                </p>

                <div
                    v-if="page.props.status === 'verification-link-sent'"
                    class="mt-2 small fw-medium text-success"
                >
                    A new verification link has been sent to your email address.
                </div>
            </div>

            <!-- Save -->
            <div class="d-flex align-items-center gap-3">
                <button
                    type="submit"
                    class="btn btn-primary"
                    :disabled="processing"
                    data-test="update-profile-button"
                >
                    {{ processing ? 'Saving...' : 'Save' }}
                </button>
            </div>
        </Form>
    </div>

    <DeleteUser />
</template>
