<script setup lang="ts">
import { computed } from 'vue'
import { useHead } from '@unhead/vue'
import { useColorMode } from '@vueuse/core'

const colorMode = useColorMode()
const themeColor = computed(() => colorMode.value === 'dark' ? '#09090b' : '#ffffff')

useHead({
  meta: [
    { name: 'theme-color', content: themeColor }
  ]
})

const links = [{
  label: 'Docs',
  to: 'https://ui.nuxt.com/docs/getting-started',
  target: '_blank' as const
}, {
  label: 'Components',
  to: 'https://ui.nuxt.com/docs/components',
  target: '_blank' as const
}, {
  label: 'Templates',
  to: 'https://ui.nuxt.com/templates',
  target: '_blank' as const
}]
</script>

<template>
  <Suspense>
    <UApp>
      <div class="flex flex-col min-h-screen">
        <UHeader :ui="{ root: 'border-transparent' }">
          <template #left>
            <RouterLink
              to="/"
              class="focus-visible:outline-3 outline-primary/25 rounded-md p-1 -ms-1"
            >
              <AppLogo class="w-auto h-6 shrink-0" />
            </RouterLink>

            <TemplateMenu />
          </template>

          <template #right>
            <UButton
              v-for="link in links"
              :key="link.label"
              :to="link.to"
              :label="link.label"
              :target="link.target"
              color="neutral"
              variant="ghost"
              class="hidden lg:inline-flex font-medium text-muted hover:text-highlighted"
            />

            <USeparator
              orientation="vertical"
              class="hidden lg:block h-5 mx-2"
            />

            <UButton
              to="https://github.com/nuxt-ui-templates/starter-vue"
              target="_blank"
              icon="simple-icons:github"
              aria-label="GitHub"
              color="neutral"
              variant="ghost"
            />

            <UColorModeButton />
          </template>

          <template #body>
            <UNavigationMenu
              :items="links"
              orientation="vertical"
              class="-mx-2.5"
            />
          </template>
        </UHeader>

        <UMain class="flex-1 flex items-center min-h-0">
          <RouterView />
        </UMain>

        <UFooter :ui="{ root: 'border-t border-muted', container: 'py-4 lg:py-4' }">
          <template #left>
            <p class="text-[13px] text-dimmed">
              Get started by editing
              <code class="font-mono text-xs text-toned">src/pages/index.vue</code>
            </p>
          </template>

          <template #right>
            <p class="hidden lg:block text-[13px] text-dimmed">
              Built with
              <a
                href="https://ui.nuxt.com"
                target="_blank"
                class="font-medium text-toned"
              >
                Nuxt UI
              </a>
              · © {{ new Date().getFullYear() }}
            </p>
          </template>
        </UFooter>
      </div>
    </UApp>
  </Suspense>
</template>
