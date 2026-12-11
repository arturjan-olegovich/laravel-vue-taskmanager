<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, useForm, router } from '@inertiajs/vue3';
import { ref, watch, onMounted, onUnmounted } from 'vue';

const props = defineProps({
    tasks: {
        type: Array,
        default: () => [],
    },
    auth: Object,
});

// Локальная копия задач для обновления через WebSocket
const localTasks = ref([...props.tasks]);

// Синхронизация с данными, полученными от Inertia
watch(
    () => props.tasks,
    (newTasks) => {
        localTasks.value = [...newTasks];
    },
    { deep: true }
);

const form = useForm({
    title: '',
});

const editingId = ref(null);
const editingTitle = ref('');

// Создание задачи
const addTask = () => {
    form.post('/tasks', {
        onSuccess: () => {
            form.reset('title');
        },
    });
};

// Изменение статуса задачи
const toggleTask = (task) => {
    router.patch(`/tasks/${task.id}`, {
        completed: !task.completed,
    });
};

// Начало редактирования
const startEdit = (task) => {
    editingId.value = task.id;
    editingTitle.value = task.title;
};

// Сохранение изменений
const saveEdit = (task) => {
    router.patch(
        `/tasks/${task.id}`,
        {
            title: editingTitle.value,
        },
        {
            onSuccess: () => {
                editingId.value = null;
                editingTitle.value = '';
            },
        }
    );
};

// Удаление задачи
const deleteTask = (task) => {
    if (confirm('Удалить задачу?')) {
        router.delete(`/tasks/${task.id}`);
    }
};

// Обновление задачи через WebSocket без дополнительного GET
const updateLocalTask = (updatedTask) => {
    if (!updatedTask || !updatedTask.id) {
        return;
    }

    const index = localTasks.value.findIndex(
        (task) => task.id === updatedTask.id
    );

    if (index !== -1) {
        // Обновляем существующую задачу
        localTasks.value[index] = {
            ...localTasks.value[index],
            ...updatedTask,
        };
    } else {
        // Добавляем новую задачу
        localTasks.value.unshift(updatedTask);
    }
};

// Подключение WebSocket
onMounted(() => {
    if (!window.Echo || !props.auth?.user?.id) {
        console.warn('Echo не инициализирован');
        return;
    }

    window.Echo
        .private(`user.${props.auth.user.id}`)
        .listen('TaskUpdated', (event) => {
            updateLocalTask(event.task);
        })
        .listen('TaskDeleted', (event) => {
            localTasks.value = localTasks.value.filter(
                (task) => task.id !== event.taskId
            );

            if (editingId.value === event.taskId) {
                editingId.value = null;
                editingTitle.value = '';
            }
        });
});

// Отключение WebSocket
onUnmounted(() => {
    if (window.Echo && props.auth?.user?.id) {
        window.Echo.leave(`user.${props.auth.user.id}`);
    }
});
</script>

<template>
    <Head title="Задачи" />

    <AuthenticatedLayout>
        <template #header>
            <h2 class="font-semibold text-xl text-gray-800 leading-tight">
                Мои задачи
            </h2>
        </template>

        <div class="py-12">
            <div class="max-w-2xl mx-auto sm:px-6 lg:px-8 space-y-4">

                <!-- Создание задачи -->
                <form
                    @submit.prevent="addTask"
                    class="flex gap-2"
                >
                    <input
                        v-model="form.title"
                        type="text"
                        placeholder="Новая задача..."
                        class="flex-1 border rounded-lg px-3 py-2"
                    />

                    <button
                        type="submit"
                        :disabled="form.processing"
                        class="bg-blue-500 text-white px-4 py-2 rounded-lg disabled:opacity-50"
                    >
                        Добавить
                    </button>
                </form>

                <div
                    v-if="form.errors.title"
                    class="text-red-600 text-sm"
                >
                    {{ form.errors.title }}
                </div>

                <!-- Список задач -->
                <ul class="space-y-2">

                    <li
                        v-for="task in localTasks"
                        :key="task.id"
                        class="flex items-center gap-3 bg-white p-3 rounded-lg shadow"
                    >

                        <!-- Изменение статуса -->
                        <input
                            type="checkbox"
                            :checked="task.completed"
                            @change="toggleTask(task)"
                            class="w-4 h-4"
                        />

                        <!-- Редактирование -->
                        <template v-if="editingId === task.id">

                            <input
                                v-model="editingTitle"
                                type="text"
                                class="flex-1 border rounded px-2 py-1"
                            />

                            <button
                                @click="saveEdit(task)"
                                class="text-green-600"
                            >
                                Сохранить
                            </button>

                            <button
                                @click="editingId = null"
                                class="text-gray-500"
                            >
                                Отмена
                            </button>

                        </template>

                        <!-- Отображение задачи -->
                        <template v-else>

                            <span
                                class="flex-1"
                                :class="{
                                    'line-through text-gray-400': task.completed
                                }"
                            >
                                {{ task.title }}
                            </span>

                            <button
                                @click="startEdit(task)"
                                class="text-blue-600"
                                title="Редактировать"
                            >
                                ✏️
                            </button>

                        </template>

                        <!-- Удаление -->
                        <button
                            @click="deleteTask(task)"
                            class="text-red-600"
                            title="Удалить"
                        >
                            🗑️
                        </button>

                    </li>

                </ul>

                <!-- Пустой список -->
                <div
                    v-if="localTasks.length === 0"
                    class="text-center text-gray-500 py-8"
                >
                    Пока нет задач. Добавьте первую!
                </div>

            </div>
        </div>
    </AuthenticatedLayout>
</template>
