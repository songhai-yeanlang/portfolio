<template>
  <PortfolioLayout
    :handle="portfolioData.handle"
    :github-url="portfolioData.githubUrl"
    :telegram-url="portfolioData.telegramUrl"
    :is-dark="isDark"
    @toggle-theme="toggleTheme"
  >
    <section
      v-reveal="40"
      aria-labelledby="not-found-heading"
      class="relative my-16 flex flex-col items-center justify-center rounded-lg border border-zinc-200 bg-white px-6 py-16 text-center dark:border-carbon-line dark:bg-carbon"
    >
      <span
        class="absolute top-0 left-1/2 -translate-x-1/2 -translate-y-1/2 bg-white px-3.5 font-mono text-[11px] font-medium tracking-[0.07em] text-zinc-900 select-none dark:bg-carbon dark:text-zinc-100"
      >
        404
      </span>

      <h1
        id="not-found-heading"
        class="text-lg font-semibold tracking-[-0.015em] text-zinc-900 dark:text-zinc-100"
      >
        Page not found
      </h1>
      <p class="mt-1.5 mb-6 max-w-sm text-xs leading-relaxed text-zinc-500 dark:text-zinc-400">
        The page you are looking for doesn't exist or may have been moved.
      </p>

      <div class="flex flex-wrap items-center justify-center gap-2.5">
        <BaseButton variant="solid" @click="router.push({ name: 'home' })">
          Back to homepage
        </BaseButton>
        <BaseButton variant="outline" @click="router.push({ name: 'projects' })">
          View all projects
        </BaseButton>
      </div>
    </section>
  </PortfolioLayout>
</template>

<script setup lang="ts">
import { useRouter } from 'vue-router'
import { portfolioData } from '@/stores/portfolioData'
import { useTheme } from '@/composables/useTheme'
import PortfolioLayout from '@/layouts/PortfolioLayout.vue'
import BaseButton from '@/components/base/baseButton.vue'

const router = useRouter()
const { isDark, toggleTheme } = useTheme()
</script>
