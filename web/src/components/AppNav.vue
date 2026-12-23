<template>
  <div>
    <aside
      class="app-sidebar fixed inset-y-0 left-0 z-40 hidden flex-col border-r border-theme-border md:flex"
      :style="{ width: sidebarWidth }"
    >
      <div
        class="flex shrink-0 items-center gap-2"
        :class="collapsed ? 'flex-col justify-center px-3 pt-3' : 'h-14 justify-between pl-5 pr-3'"
      >
        <router-link to="/dashboard" class="flex min-w-0 items-center gap-2 text-theme-text">
          <AppLogo :alt="$t('common.logo_alt')" class="h-8 w-auto shrink-0" />
          <span v-if="!collapsed" class="truncate text-sm font-semibold">{{ $t('common.app_name') }}</span>
        </router-link>
        <button
          type="button"
          class="icon-btn"
          :aria-label="collapsed ? $t('nav.expand_menu') : $t('nav.collapse_menu')"
          :title="collapsed ? $t('nav.expand_menu') : $t('nav.collapse_menu')"
          :aria-expanded="!collapsed"
          @click="toggleCollapsed"
        >
          <svg class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.75" aria-hidden="true">
            <rect x="3" y="4" width="18" height="16" rx="2" />
            <path stroke-linecap="round" d="M9 4v16" />
          </svg>
        </button>
      </div>

      <nav class="flex-1 overflow-y-auto px-3 pb-4 pt-4" :aria-label="$t('nav.menu')">
        <div v-for="section in navSections" :key="section.key" class="mt-4 first:mt-0">
          <p v-if="!collapsed" class="side-heading">{{ section.label }}</p>
          <div v-else class="mx-2 mb-2 border-t border-theme-border" aria-hidden="true" />
          <router-link
            v-for="item in section.items"
            :key="item.to"
            :to="item.to"
            :class="[isActive(item.to) ? 'side-link-active' : 'side-link', { 'justify-center': collapsed }]"
            :title="collapsed ? item.label : undefined"
          >
            <svg class="h-4 w-4 shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.75" aria-hidden="true">
              <path stroke-linecap="round" stroke-linejoin="round" :d="ICONS[item.key]" />
            </svg>
            <span v-if="!collapsed" class="truncate">{{ item.label }}</span>
          </router-link>
        </div>
      </nav>

      <div class="flex shrink-0 flex-col gap-0.5 border-t border-theme-border p-3">
        <a
          v-for="link in helpLinks"
          :key="link.href"
          :href="link.href"
          target="_blank"
          rel="noopener noreferrer"
          class="side-link"
          :class="{ 'justify-center': collapsed }"
          :title="collapsed ? link.label : undefined"
        >
          <svg class="h-4 w-4 shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.75" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" :d="link.icon" />
          </svg>
          <span v-if="!collapsed" class="truncate">{{ link.label }}</span>
        </a>
      </div>
    </aside>

    <header class="app-topbar sticky top-0 z-30 border-b border-theme-border">
      <div class="flex h-12 items-center justify-between gap-3 px-3 sm:px-4">
        <div class="flex min-w-0 items-center gap-2">
          <router-link to="/dashboard" class="shrink-0 text-theme-text md:hidden">
            <AppLogo :alt="$t('common.logo_alt')" class="h-7 w-auto" />
          </router-link>
          <nav v-if="breadcrumb.length" class="flex min-w-0 items-center gap-1.5 text-sm" aria-label="Breadcrumb">
            <template v-for="(crumb, index) in breadcrumb" :key="crumb">
              <span v-if="index" class="text-theme-textLight" aria-hidden="true">/</span>
              <span
                class="truncate"
                :class="index === breadcrumb.length - 1 ? 'font-semibold text-theme-text' : 'text-theme-textLight'"
                :aria-current="index === breadcrumb.length - 1 ? 'page' : undefined"
              >{{ crumb }}</span>
            </template>
          </nav>
        </div>

        <div class="relative flex items-center" ref="dropdownRef">
          <button
            type="button"
            @click.stop="toggleDropdown"
            class="flex h-8 w-8 items-center justify-center rounded-full hover:bg-theme-hover focus:outline-none focus-visible:ring-2 focus-visible:ring-primary-800"
            :aria-expanded="open"
            aria-haspopup="true"
            :aria-label="isMobile ? $t('nav.menu') : $t('nav.user_menu')"
          >
            <img :src="user?.avatar ?? ''" :alt="user?.email ?? ''" class="h-7 w-7 rounded-full bg-primary-200 object-cover">
          </button>
          <Transition
            enter-active-class="transition ease-out duration-100"
            enter-from-class="opacity-0 scale-95"
            enter-to-class="opacity-100 scale-100"
            leave-active-class="transition ease-in duration-75"
            leave-from-class="opacity-100 scale-100"
            leave-to-class="opacity-0 scale-95"
          >
            <div
              v-show="open"
              class="absolute right-0 top-full z-50 mt-2 w-56 max-h-[24rem] overflow-y-auto rounded-lg border border-theme-border bg-white py-1 shadow-lg origin-top-right focus:outline-none"
              role="menu"
            >
              <!-- Nav links move here on small screens, where the sidebar is hidden -->
              <div v-if="isMobile" class="border-b border-theme-border py-1">
                <router-link
                  v-for="item in navItems"
                  :key="item.to"
                  :to="item.to"
                  :class="[isActive(item.to) ? 'bg-theme-hover text-theme-text' : 'text-theme-text hover:bg-theme-hover']"
                  class="block px-4 py-2 text-sm font-medium"
                  role="menuitem"
                  @click="open = false"
                >
                  {{ item.label }}
                </router-link>
              </div>
              <div class="border-b border-theme-border px-4 py-3">
                <p v-if="user?.name" class="text-sm font-semibold text-theme-text truncate">
                  {{ user.name }}
                </p>
                <p class="text-sm truncate" :class="user?.name ? 'text-theme-textLight' : 'text-theme-text'">
                  {{ user?.email ?? '' }}
                </p>
              </div>
              <div class="py-1">
                <router-link
                  to="/profile"
                  class="block px-4 py-2 text-sm text-theme-text hover:bg-theme-hover"
                  role="menuitem"
                  @click="open = false"
                >
                  {{ $t('nav.profile') }}
                </router-link>
                <router-link
                  to="/select-workspace"
                  class="block px-4 py-2 text-sm text-theme-text hover:bg-theme-hover"
                  role="menuitem"
                  @click="open = false"
                >
                  {{ $t('nav.select_workspace') }}
                </router-link>
                <button
                  type="button"
                  class="block w-full px-4 py-2 text-left text-sm text-theme-text hover:bg-theme-hover"
                  role="menuitem"
                  @click="handleLogout"
                >
                  {{ $t('nav.logout') }}
                </button>
              </div>
            </div>
          </Transition>
        </div>
      </div>
    </header>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useI18n } from 'vue-i18n'
import { auth_api } from '@/api'
import { user, clearUser } from '@/lib/auth'
import { canManageWorkspace } from '@/lib/permission'
import { loadWorkspaceFromStorage, removeWorkspaceFromStorage } from '@/utils/storage'
import { applyLocale, applyTheme, applyUserPreferences, readStoredLocale, readStoredTheme } from '@/lib/preferences'
import AppLogo from '@/components/AppLogo.vue'

const route = useRoute()
const router = useRouter()
const dropdownRef = ref(null)
const open = ref(false)
const isMobile = ref(false)

const MOBILE_BREAKPOINT = 768
const COLLAPSED_STORAGE_KEY = 'inbox_sidebar_collapsed'
const SIDEBAR_WIDTH = '232px'
const SIDEBAR_COLLAPSED_WIDTH = '60px'

// One stroke icon (a 24x24 path) per sidebar page.
const ICONS = {
  dashboard: 'M4 4h7v7H4zM13 4h7v7h-7zM4 13h7v7H4zM13 13h7v7h-7z',
  workspaces: 'M3 7h18v13H3zM3 7l3-3h12l3 3M3 12h18',
  members: 'M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2M9 11a4 4 0 1 0 0-8a4 4 0 0 0 0 8M22 21v-2a4 4 0 0 0-3-3.9M16 3.1a4 4 0 0 1 0 7.8',
  settings: 'M12 9a3 3 0 1 0 0 6a3 3 0 0 0 0-6M12 2v3M12 19v3M2 12h3M19 12h3M4.9 4.9l2.1 2.1M17 17l2.1 2.1M4.9 19.1 7 17M17 7l2.1-2.1',
  users: 'M12 12a4 4 0 1 0 0-8a4 4 0 0 0 0 8M4 21a8 8 0 0 1 16 0',
  platform: 'M12 3l8 4v5c0 5-3.5 8-8 9-4.5-1-8-4-8-9V7z',
}

const HELP_ICONS = {
  help_center: 'M12 21a9 9 0 1 0 0-18 9 9 0 0 0 0 18zM9.5 9.5a2.5 2.5 0 1 1 3.5 2.3c-.6.3-1 .9-1 1.6v.6M12 17h.01',
  report_issue: 'M4 5h16v11H9l-5 4zM8 9h8M8 12h5',
}

const { t } = useI18n()

const collapsed = ref(localStorage.getItem(COLLAPSED_STORAGE_KEY) === '1')

function initPreferences() {
  if (user.value?.theme && user.value?.language) {
    applyUserPreferences(user.value)
    return
  }
  applyTheme(readStoredTheme())
  applyLocale(readStoredLocale())
}

const canManageWorkspaceNav = computed(() => canManageWorkspace(user.value, loadWorkspaceFromStorage()))

const sidebarWidth = computed(() => (collapsed.value ? SIDEBAR_COLLAPSED_WIDTH : SIDEBAR_WIDTH))

const navSections = computed(() => {
  const canManage = canManageWorkspaceNav.value
  const isAdmin = user.value?.role === 'admin'

  return [
    {
      key: 'overview',
      label: t('nav.overview'),
      items: [
        { to: '/dashboard', key: 'dashboard', label: t('nav.dashboard') },
      ],
    },
    {
      key: 'workspace',
      label: t('nav.workspace'),
      items: [
        { to: '/workspaces', key: 'workspaces', label: t('workspaces.title') },
        ...(canManage ? [
          { to: '/members', key: 'members', label: t('nav.members') },
          { to: '/settings', key: 'settings', label: t('nav.settings') },
        ] : []),
      ],
    },
    {
      key: 'administration',
      label: t('nav.administration'),
      items: [
        ...(isAdmin ? [
          { to: '/users', key: 'users', label: t('nav.users') },
          { to: '/platform', key: 'platform', label: t('nav.platform') },
        ] : []),
      ],
    },
  ].filter((section) => section.items.length)
})

const navItems = computed(() => navSections.value.flatMap((section) => section.items))

const helpLinks = computed(() => [
  { href: 'https://github.com/Clivern/Mut#readme', label: t('nav.help_center'), icon: HELP_ICONS.help_center },
  { href: 'https://github.com/Clivern/Mut/issues', label: t('nav.report_issue'), icon: HELP_ICONS.report_issue },
])

// The section and page names shown in the top bar, such as Workspace / Members.
const breadcrumb = computed(() => {
  for (const section of navSections.value) {
    const item = section.items.find((entry) => isActive(entry.to))

    if (item) {
      return [section.label, item.label]
    }
  }

  return [route.meta.title]
})

function isActive(path) {
  return route.path === path || (path !== '/dashboard' && route.path.startsWith(path + '/'))
}

// Pages pad their content by --sidebar-w (see .app-shell in style.css).
function applySidebarWidth() {
  document.documentElement.style.setProperty('--sidebar-w', sidebarWidth.value)
}

function toggleCollapsed() {
  collapsed.value = !collapsed.value
  localStorage.setItem(COLLAPSED_STORAGE_KEY, collapsed.value ? '1' : '0')
}

// Set before the first render, so the page never paints without its sidebar padding.
applySidebarWidth()
watch(sidebarWidth, applySidebarWidth)

function checkMobile() {
  isMobile.value = window.innerWidth < MOBILE_BREAKPOINT
}

function toggleDropdown() {
  open.value = !open.value
}

async function handleLogout() {
  open.value = false
  removeWorkspaceFromStorage()
  clearUser()

  try {
    await auth_api.logout()
  } catch (err) {
    console.error('Logout failed:', err)
  }
  router.push('/login')
}

function onClickOutside(event) {
  if (dropdownRef.value && !dropdownRef.value.contains(event.target)) {
    open.value = false
  }
}

onMounted(() => {
  initPreferences()
  checkMobile()
  window.addEventListener('resize', checkMobile)
  document.addEventListener('click', onClickOutside)
})

onUnmounted(() => {
  window.removeEventListener('resize', checkMobile)
  document.removeEventListener('click', onClickOutside)
})
</script>
