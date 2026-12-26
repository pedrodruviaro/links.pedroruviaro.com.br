<script setup lang="ts">
import gsap from "gsap"
import type { NuxtError } from "#app"

const props = defineProps<{ error: NuxtError }>()

const lines = computed(() =>
  props.error.statusCode === 404
    ? ["Página não", "encontrada"]
    : ["Algo deu", "errado"]
)

useSeoMeta({
  title: () => `${lines.value.join(" ")} - pedroruviaro`,
})

const handleError = () => clearError({ redirect: "/" })

const page = useTemplateRef<HTMLElement>("page")

onMounted(() => {
  document.documentElement.classList.remove("intro")
  if (prefersReducedMotion()) return
  const select = gsap.utils.selector(page.value)
  gsap
    .timeline()
    .from(select("[data-badge]"), { scale: 0, rotation: -160, duration: 1.1, ease: "elastic.out(1, 0.6)" })
    .from(select("h1 span"), { opacity: 0, y: 40, duration: 0.8, ease: "expo.out", stagger: 0.08 }, 0.15)
    .from(select("button"), { opacity: 0, y: 40, duration: 0.8, ease: "back.out(1.6)" }, 0.35)
})
</script>

<template>
  <main
    ref="page"
    class="grid min-h-svh content-center justify-items-center gap-7 bg-moss-deep p-4 text-center text-paper"
  >
    <Badge data-badge class="w-28" />
    <h1 class="text-[40px] leading-none font-semibold tracking-[-0.055em]">
      <span v-for="line in lines" :key="line" class="block">{{ line }}</span>
    </h1>
    <button
      type="button"
      class="h-12 w-full max-w-90 cursor-pointer rounded-full bg-paper font-medium tracking-tight text-ink focus-visible:outline-2 focus-visible:outline-offset-3 focus-visible:outline-paper"
      @click="handleError"
    >
      Voltar ao início
    </button>
  </main>
</template>
