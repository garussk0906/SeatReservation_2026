<script setup>
import { RouterView, useRoute } from 'vue-router'
import NotificationToast from './components/NotificationToast.vue'
import Header from './components/Header.vue'
import { useAuthStore } from './stores/auth'
import { useServerNotificationStore } from './stores/serverNotifications'
import { computed, watch, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import './styles/variables.css'

const route = useRoute()
const router = useRouter()
const authStore = useAuthStore()
const serverNotificationStore = useServerNotificationStore()

// Загружаем уведомления после авторизации
const loadServerNotifications = async () => {
  if (authStore.isAuthenticated) {
    try {
      await serverNotificationStore.fetchMyNotifications(5, 0)
    } catch (e) {
      // Не критично
    }
  }
}

// Следим за изменением авторизации
watch(() => authStore.isAuthenticated, (isAuth) => {
  if (isAuth) {
    loadServerNotifications()
  }
}, { immediate: true })

// Показываем Header только для авторизованных пользователей
// Исключение: страница редактора помещений (RoomEditor)
const showHeader = computed(() => {
  return authStore.isAuthenticated && route.name !== 'Login' && route.name !== 'RoomEditor'
})

// Настройки заголовка в зависимости от маршрута
const headerConfig = computed(() => {
  const isAdmin = authStore.user?.is_admin || false

  switch (route.name) {
    case 'Dashboard':
      return {
        title: 'Панель управления',
        showLogout: true,
        actions: []
      }
    case 'Booking':
      return {
        title: 'Бронирование рабочего места',
        showLogout: true,
        actions: [
          {
            key: 'back',
            text: '← Назад к дашборду',
            className: 'back-btn',
            onClick: () => router.push('/dashboard')
          },
          {
            key: 'toggle',
            text: 'Мои бронирования',
            className: 'toggle-btn',
            onClick: () => {
              // Это действие должно обрабатываться на странице Booking
              window.dispatchEvent(new CustomEvent('toggle-booking-mode'))
            }
          }
        ]
      }
    case 'Profile':
      return {
        title: 'Профиль пользователя',
        showLogout: true,
        actions: [
          {
            key: 'back',
            text: '← Назад к дашборду',
            className: 'back-btn',
            onClick: () => router.push('/dashboard')
          }
        ]
      }
    case 'AdminPanel':
      return {
        title: 'Административная панель',
        showLogout: true,
        actions: [
          {
            key: 'back',
            text: '← Назад к дашборду',
            className: 'back-btn',
            onClick: () => router.push('/dashboard')
          }
        ]
      }
    case 'Notifications':
      return {
        title: 'Мои уведомления',
        showLogout: true,
        actions: [
          {
            key: 'back',
            text: '← Назад к дашборду',
            className: 'back-btn',
            onClick: () => router.push('/dashboard')
          }
        ]
      }
    default:
      return {
        title: 'Система бронирования',
        showLogout: true,
        actions: []
      }
  }
})

// Обработчик выхода
const handleLogout = () => {
  authStore.logout()
  router.push('/login')
}
</script>

<template>
  <div id="app">
    <Header
      v-if="showHeader"
      :title="headerConfig.title"
      :actions="headerConfig.actions"
      :show-logout="headerConfig.showLogout"
      @logout="handleLogout"
    />
    <RouterView />
    <NotificationToast />
  </div>
</template>

<style>
@import './styles/variables.css';

#app {
  font-family: var(--font-family);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: var(--text-body);
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
  -webkit-user-drag: none;
  user-drag: none;
  -khtml-user-drag: none;
  -webkit-touch-callout: none;
}

button,
.header-action-btn,
.nav-btn,
.filter-btn,
.today-btn,
.logout-btn,
.back-btn,
.toggle-btn,
.feature-action,
.cancel-btn,
.book-workspace-btn {
  -webkit-appearance: button;
  appearance: button;
  touch-action: manipulation;
  -webkit-tap-highlight-color: transparent;
  font-family: var(--font-family);
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-semibold);
  transition: var(--transition-base);
}

body {
  font-family: inherit;
  line-height: var(--line-height-normal);
}

/* ============================================
 * ГЛОБАЛЬНАЯ МОБИЛЬНАЯ АДАПТИВНОСТЬ
 * ============================================ */

/* Уменьшаем масштаб на мобильных для компактности */
@media (max-width: 768px) {
  :root {
    --font-size-xs: 0.6875rem;    /* 11px */
    --font-size-sm: 0.8125rem;    /* 13px */
    --font-size-base: 0.9375rem;  /* 15px */
    --font-size-lg: 1.0625rem;    /* 17px */
    --font-size-xl: 1.1875rem;    /* 19px */
    --font-size-2xl: 1.375rem;    /* 22px */
  }
}

@media (max-width: 480px) {
  :root {
    --font-size-xs: 0.625rem;     /* 10px */
    --font-size-sm: 0.75rem;      /* 12px */
    --font-size-base: 0.875rem;   /* 14px */
    --font-size-lg: 1rem;         /* 16px */
    --font-size-xl: 1.125rem;     /* 18px */
    --font-size-2xl: 1.25rem;     /* 20px */
    
    --spacing-xs: 0.375rem;   /* 6px */
    --spacing-sm: 0.75rem;    /* 12px */
    --spacing-md: 1rem;       /* 16px */
    --spacing-lg: 1.5rem;     /* 24px */
  }
}
</style>
