<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, useForm, router } from '@inertiajs/vue3';
import { ref } from 'vue';
import { onMounted, onUnmounted } from 'vue';

const props = defineProps({
    tasks: Array,
    auth: Object
});

const form = useForm({ title: '' });
const editingId = ref(null);
const editingTitle = ref('');

const addTask = () => {
    form.post('/tasks', {
        onSuccess: () => form.reset('title'),
    });
};

const toggleTask = (task) => {
    router.patch(`/tasks/${task.id}`, { completed: !task.completed });
};

const startEdit = (task) => {
    editingId.value = task.id;
    editingTitle.value = task.title;
};

const saveEdit = (task) => {
    router.patch(`/tasks/${task.id}`, { title: editingTitle.value }, {
        onSuccess: () => { editingId.value = null; },
    });
};

const deleteTask = (task) => {
    if (confirm('Удалить задачу?')) {
        router.delete(`/tasks/${task.id}`);
    }
};


onMounted(() => {
    window.Echo.private(`user.${props.auth.user.id}`)
        .listen('TaskUpdated', (event) => {
            console.log('Сокет прилетел:', event.task);

            // Обновляем только пропс tasks, чтобы Inertia перерисовала список
            router.reload({ only: ['tasks'], preserveScroll: true });
        });
});

onUnmounted(() => {
    window.Echo.leaveChannel(`private-user.${props.auth.user.id}`);
});

</script>

<template>
    <Head title="Задачи" />
    <AuthenticatedLayout>
        <template #header>
            <h2 class="font-semibold text-xl text-gray-800 leading-tight">Мои задачи</h2>
        </template>

        <div class="py-12">
            <div class="max-w-2xl mx-auto sm:px-6 lg:px-8 space-y-4">

                <!-- Create -->
                <form @submit.prevent="addTask" class="flex gap-2">
                    <input v-model="form.title" type="text" placeholder="Новая задача..."
                           class="flex-1 border rounded-lg px-3 py-2" />
                    <button type="submit" :disabled="form.processing"
                            class="bg-blue-500 text-white px-4 py-2 rounded-lg">
                        Добавить
                    </button>
                </form>
                <div v-if="form.errors.title" class="text-red-600 text-sm">{{ form.errors.title }}</div>

                <!-- Read -->
                <ul class="space-y-2">
                    <li v-for="task in tasks" :key="task.id"
                        class="flex items-center gap-3 bg-white p-3 rounded-lg shadow">

                        <!-- Update (toggle) -->
                        <input type="checkbox" :checked="task.completed"
                               @change="toggleTask(task)" class="w-4 h-4" />

                        <!-- Update (rename) -->
                        <template v-if="editingId === task.id">
                            <input v-model="editingTitle" type="text"
                                   class="flex-1 border rounded px-2 py-1" />
                            <button @click="saveEdit(task)" class="text-green-600">Сохранить</button>
                            <button @click="editingId = null" class="text-gray-500">Отмена</button>
                        </template>
                        <template v-else>
                            <span class="flex-1" :class="{ 'line-through text-gray-400': task.completed }">
                                {{ task.title }}
                            </span>
                            <button @click="startEdit(task)" class="text-blue-600">✏️</button>
                        </template>

                        <!-- Delete -->
                        <button @click="deleteTask(task)" class="text-red-600">🗑️</button>
                    </li>
                </ul>

                <div v-if="tasks.length === 0" class="text-center text-gray-500 py-8">
                    Пока нет задач. Добавьте первую!
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
