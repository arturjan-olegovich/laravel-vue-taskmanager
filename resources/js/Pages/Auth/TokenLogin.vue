<script setup>
import { ref } from 'vue';
import { router } from '@inertiajs/vue3';
import api from '@/services/api';

const email = ref('');
const password = ref('');
const error = ref('');

const login = async () => {
    error.value = '';

    try {
        const response = await api.post('/login', {
            email: email.value,
            password: password.value,
            device_name: 'vue-app',
        });

        localStorage.setItem(
            'auth_token',
            response.data.token
        );

        router.visit('/dashboard');

    } catch (e) {
        error.value =
            e.response?.data?.message || 'Ошибка авторизации';
    }
};
</script>

<template>
    <div>
        <h1>Авторизация</h1>

        <form @submit.prevent="login">
            <input
                v-model="email"
                type="email"
                placeholder="Email"
            />

            <input
                v-model="password"
                type="password"
                placeholder="Пароль"
            />

            <button type="submit">
                Войти
            </button>
        </form>

        <p v-if="error">{{ error }}</p>
    </div>
</template>
