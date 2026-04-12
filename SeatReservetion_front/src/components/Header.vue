/**
 * Header - шапка приложения с заголовком страницы, кнопками действий и профилем пользователя.
 */
<template>
  <header class="app-header">
    <div class="header-content">
      <div class="header-left">
        <h1 class="header-title">{{ title }}</h1>
      </div>

      <div class="header-right">
        <!-- Кнопка админки (только для админов) -->
        <button
          v-if="authStore.isAdmin"
          @click="goToAdmin"
          class="header-action-btn admin-btn"
        >
          <svg class="btn-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/>
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
          </svg>
          <span class="btn-text">Админка</span>
        </button>

        <div v-if="hasActions" class="header-actions">
          <button
            v-for="action in actions"
            :key="action.key"
            :class="['header-action-btn', action.className]"
            @click="action.onClick"
          >
            <svg v-if="action.icon === 'settings'" class="btn-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/>
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
            </svg>
            <span class="btn-text">{{ action.text }}</span>
          </button>
        </div>

        <!-- Уведомления (колокольчик) -->
        <NotificationsDropdown />

        <div class="user-section">
          <div v-if="authStore.user" class="user-avatar"
               :title="`${authStore.user.first_name || ''} ${authStore.user.last_name || ''}`.trim()"
               @click="goToProfile">
            {{ getInitials() }}
          </div>

          <button v-if="showLogout" @click="handleLogout" class="logout-btn">
            <span class="btn-text">Выйти</span>
            <svg class="logout-icon-mobile" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"/>
            </svg>
          </button>
        </div>

        <!-- Бургер-меню для мобильных -->
        <button class="burger-menu-btn" @click="toggleMobileMenu" aria-label="Открыть меню">
          <span :class="['burger-line', 'line-1', { active: isMobileMenuOpen }]"></span>
          <span :class="['burger-line', 'line-2', { active: isMobileMenuOpen }]"></span>
          <span :class="['burger-line', 'line-3', { active: isMobileMenuOpen }]"></span>
        </button>
      </div>
    </div>

    <!-- Мобильное выпадающее меню -->
    <transition name="mobile-menu">
      <div v-if="isMobileMenuOpen" class="mobile-menu" @click="closeMobileMenu">
        <div class="mobile-menu-content" @click.stop>
          <button
            v-if="authStore.isAdmin"
            @click="handleMobileMenuAction(goToAdmin)"
            class="mobile-menu-item admin-btn"
          >
            <svg class="mobile-menu-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/>
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
            </svg>
            Админка
          </button>

          <button
            v-for="action in actions"
            :key="action.key"
            :class="['mobile-menu-item', action.className]"
            @click="handleMobileMenuAction(action.onClick)"
          >
            {{ action.text }}
          </button>

          <button
            @click="handleMobileMenuAction(goToProfile)"
            class="mobile-menu-item profile-btn"
          >
            <div class="mobile-user-avatar">{{ getInitials() }}</div>
            <span>Профиль</span>
          </button>

          <button
            v-if="showLogout"
            @click="handleMobileMenuAction(handleLogout)"
            class="mobile-menu-item logout-btn-mobile"
          >
            <svg class="mobile-menu-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"/>
            </svg>
            Выйти
          </button>
        </div>
      </div>
    </transition>
  </header>
</template>

<script setup>
import { computed, ref, onMounted, onUnmounted } from 'vue'
import { useAuthStore } from '../stores/auth'
import { useRouter } from 'vue-router'
import NotificationsDropdown from './NotificationsDropdown.vue'

const props = defineProps({
  title: {
    type: String,
    required: true
  },
  userGreeting: {
    type: String,
    default: ''
  },
  actions: {
    type: Array,
    default: () => []
  },
  showLogout: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['logout'])

const authStore = useAuthStore()
const router = useRouter()

const isMobileMenuOpen = ref(false)

const hasActions = computed(() => {
  return props.actions && props.actions.length > 0
})

const getInitials = () => {
  if (!authStore.user) return 'U'
  const firstName = authStore.user.first_name || ''
  const lastName = authStore.user.last_name || ''
  return `${firstName.charAt(0)}${lastName.charAt(0)}`.toUpperCase() || 'U'
}

const goToProfile = () => {
  router.push('/profile')
}

const goToAdmin = () => {
  router.push('/admin')
}

const handleLogout = () => {
  if (emit('logout')) {
    emit('logout')
  } else {
    authStore.logout()
    router.push('/login')
  }
}

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

// Обработчик действий из мобильного меню с задержкой закрытия
const handleMobileMenuAction = (action) => {
  // Сначала выполняем действие
  if (typeof action === 'function') {
    action()
  }
  // Закрываем меню с небольшой задержкой (чтобы transition навигации успел начаться)
  setTimeout(() => {
    closeMobileMenu()
  }, 150)
}

// Закрытие меню при клике вне
const handleClickOutside = (event) => {
  if (isMobileMenuOpen.value && !event.target.closest('.mobile-menu') && !event.target.closest('.burger-menu-btn')) {
    closeMobileMenu()
  }
}

// Закрытие меню при ресайзе на десктоп
const handleResize = () => {
  if (window.innerWidth > 768) {
    closeMobileMenu()
  }
}

onMounted(() => {
  document.addEventListener('click', handleClickOutside)
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  document.removeEventListener('click', handleClickOutside)
  window.removeEventListener('resize', handleResize)
})
</script>

<style scoped>
.app-header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: var(--z-sticky);
  padding: var(--spacing-lg) 20px 0 20px;
  background: transparent;
  min-height: 80px;
  border-bottom: none;
}

.header-content {
  background: rgba(255, 255, 255, 0.15);
  padding: 1.2rem 2rem;
  box-shadow: var(--shadow-lg);
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-radius: var(--radius-lg);
  margin: 0 30px;
  backdrop-filter: var(--backdrop-filter);
  border: 1px solid rgba(129, 119, 119, 0.2);
  position: relative;
  z-index: 1;
}

.header-left {
  flex: 1;
  min-width: 0;
}

.header-title {
  margin: 0;
  color: var(--text-white);
  font-size: var(--font-size-2xl);
  font-weight: var(--font-weight-semibold);
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.3);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.header-right {
  display: flex;
  align-items: center;
  gap: var(--spacing-lg);
  position: relative;
  z-index: 2;
}

/* Уведомления */
.notifications-dropdown-wrapper {
  display: flex;
  align-items: center;
}

.user-section {
  display: flex;
  align-items: center;
  gap: var(--spacing-lg);
}

.user-avatar {
  width: 40px;
  height: 40px;
  border-radius: var(--radius-full);
  background: var(--primary-gradient);
  color: var(--text-white);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-semibold);
  box-shadow: var(--shadow-primary);
  transition: var(--transition-base);
  cursor: pointer;
  flex-shrink: 0;
}

.user-avatar:hover {
  transform: var(--hover-transform);
  box-shadow: 0 8px 25px rgba(102, 126, 234, 0.4);
}

.header-actions {
  display: flex;
  gap: var(--spacing-lg);
  align-items: center;
  position: relative;
  z-index: 3;
}

.btn-icon {
  width: 18px;
  height: 18px;
  margin-right: 0.5rem;
  vertical-align: middle;
  flex-shrink: 0;
}

.logout-icon-mobile {
  width: 18px;
  height: 18px;
  display: none;
}

.header-action-btn {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: var(--radius-md);
  cursor: pointer;
  transition: var(--transition-base);
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-semibold);
  box-shadow: var(--shadow-md);
  white-space: nowrap;
  display: inline-flex;
  align-items: center;
  position: relative;
  z-index: 4;
}

.header-action-btn.back-btn {
  background: var(--gradient-blue);
  color: var(--text-white);
}

.header-action-btn.back-btn:hover {
  background: var(--gradient-blue-hover);
  transform: var(--hover-transform);
  box-shadow: 0 8px 25px rgba(52, 152, 219, 0.4);
}

.header-action-btn.toggle-btn {
  background: var(--gradient-green);
  color: var(--text-white);
}

.header-action-btn.toggle-btn:hover {
  background: var(--gradient-green-hover);
  transform: var(--hover-transform);
  box-shadow: 0 8px 25px rgba(39, 174, 96, 0.4);
}

.header-action-btn.admin-btn {
  background: var(--gradient-purple);
  color: var(--text-white);
}

.header-action-btn.admin-btn:hover {
  background: var(--gradient-purple-hover);
  transform: var(--hover-transform);
  box-shadow: 0 8px 25px rgba(155, 89, 182, 0.4);
}

.logout-btn {
  padding: 0.5rem 1rem;
  background: var(--gradient-danger);
  color: var(--text-white);
  border: none;
  border-radius: var(--radius-sm);
  cursor: pointer;
  transition: var(--transition-base);
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-semibold);
  box-shadow: 0 4px 12px rgba(231, 76, 60, 0.3);
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.logout-btn:hover {
  background: var(--gradient-danger-hover);
  transform: var(--hover-transform);
  box-shadow: 0 8px 25px rgba(231, 76, 60, 0.4);
}

/* Бургер-меню (скрыто на десктопе) */
.burger-menu-btn {
  display: none;
  flex-direction: column;
  justify-content: space-between;
  width: 32px;
  height: 24px;
  background: transparent;
  border: none;
  cursor: pointer;
  padding: 0;
  z-index: 1001;
}

.burger-line {
  width: 100%;
  height: 3px;
  background: var(--text-white);
  border-radius: 2px;
  transition: all 0.3s ease;
}

.burger-line.line-1.active {
  transform: translateY(10.5px) rotate(45deg);
}

.burger-line.line-2.active {
  opacity: 0;
}

.burger-line.line-3.active {
  transform: translateY(-10.5px) rotate(-45deg);
}

/* Мобильное выпадающее меню */
.mobile-menu {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: 1000;
  padding-top: 80px;
  display: flex;
  justify-content: flex-start;
  align-items: flex-start;
}

.mobile-menu-content {
  background: white;
  border-radius: 0 0 var(--radius-lg) var(--radius-lg);
  padding: 1rem;
  box-shadow: var(--shadow-xl);
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  max-height: calc(100vh - 80px);
  overflow-y: auto;
  width: 100%;
  max-width: 400px;
}

.mobile-menu-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  border: none;
  border-radius: var(--radius-md);
  background: var(--bg-light);
  color: var(--text-primary);
  font-size: var(--font-size-base);
  font-weight: var(--font-weight-semibold);
  cursor: pointer;
  transition: var(--transition-base);
  width: 100%;
  text-align: left;
}

.mobile-menu-item:hover {
  background: var(--gradient-card-light);
  transform: translateX(4px);
}

.mobile-menu-item.admin-btn {
  background: var(--gradient-purple);
  color: white;
}

.mobile-menu-item.logout-btn-mobile {
  background: var(--gradient-danger);
  color: white;
  margin-top: 0.5rem;
}

.mobile-menu-icon {
  width: 24px;
  height: 24px;
  flex-shrink: 0;
}

.mobile-user-avatar {
  width: 36px;
  height: 36px;
  border-radius: var(--radius-full);
  background: var(--primary-gradient);
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-semibold);
  flex-shrink: 0;
}

/* Transition для мобильного меню */
.mobile-menu-enter-active,
.mobile-menu-leave-active {
  transition: opacity 0.3s ease;
}

.mobile-menu-enter-from,
.mobile-menu-leave-to {
  opacity: 0;
}

/* ============================================
 * АДАПТИВНОСТЬ
 * ============================================ */

/* Планшет (до 1024px) */
@media (max-width: 1024px) {
  .header-content {
    margin: 0 15px;
    padding: 1rem 1.5rem;
  }

  .header-title {
    font-size: var(--font-size-xl);
  }

  .header-action-btn {
    padding: 0.6rem 1rem;
    font-size: var(--font-size-xs);
  }

  .btn-text {
    display: none;
  }

  .btn-icon {
    margin-right: 0;
  }

  .logout-btn .btn-text {
    display: none;
  }

  .logout-icon-mobile {
    display: block;
  }
}

/* Мобильные (до 768px) */
@media (max-width: 768px) {
  .app-header {
    padding: var(--spacing-sm) 10px 0 10px;
    min-height: 60px;
  }

  .header-content {
    padding: 0.75rem 1rem;
    margin: 0 10px;
    border-radius: var(--radius-md);
  }

  .header-left {
    flex: 1;
    min-width: 0;
  }

  .header-title {
    font-size: var(--font-size-lg);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .header-right {
    gap: var(--spacing-sm);
  }

  /* Скрываем все кнопки кроме уведомлений, аватара и бургера */
  .header-actions,
  .user-section .logout-btn {
    display: none;
  }

  .user-section {
    gap: var(--spacing-sm);
  }

  .user-avatar {
    width: 32px;
    height: 32px;
    font-size: var(--font-size-xs);
  }

  /* Показываем бургер-меню */
  .burger-menu-btn {
    display: flex;
  }

  /* Уведомления уменьшаем */
  .notifications-dropdown-wrapper {
    transform: scale(0.9);
  }
}

/* Маленькие мобильные (до 480px) */
@media (max-width: 480px) {
  .app-header {
    padding: 0.5rem 5px 0 5px;
    min-height: 50px;
  }

  .header-content {
    padding: 0.6rem 0.75rem;
    margin: 0 5px;
    border-radius: var(--radius-sm);
  }

  .header-title {
    font-size: var(--font-size-base);
  }

  .user-avatar {
    width: 28px;
    height: 28px;
    font-size: 10px;
  }

  .burger-menu-btn {
    width: 28px;
    height: 20px;
  }

  .burger-line {
    height: 2px;
  }

  .mobile-menu-content {
    padding: 0.75rem;
  }

  .mobile-menu-item {
    padding: 0.875rem;
    font-size: var(--font-size-sm);
  }
}
</style>
