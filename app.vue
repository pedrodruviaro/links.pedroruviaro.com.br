<script setup lang="ts">
import interUrl from "@fontsource-variable/inter/files/inter-latin-wght-normal.woff2?url"

/**
 * Antes da primeira pintura, prepara a abertura (CSS em pages/index.vue).
 * Ao voltar de um link, pula direto para a página. Se o JavaScript falhar,
 * os links aparecem sozinhos.
 */
const introScript = `(function(){
  if (matchMedia("(prefers-reduced-motion: reduce)").matches) return
  var nav = performance.getEntriesByType("navigation")[0]
  if (nav && nav.type === "back_forward") return
  var c = document.documentElement.classList
  c.add("intro")
  window.__introFallback = setTimeout(function(){ c.remove("intro") }, 5000)
})()`

useHead({
  htmlAttrs: {
    lang: "pt-BR",
  },
  meta: [{ name: "theme-color", content: "#1c1c1c" }],
  link: [
    { rel: "preload", as: "font", type: "font/woff2", href: interUrl, crossorigin: "" },
  ],
  script: [{ innerHTML: introScript, tagPosition: "head" }],
  titleTemplate: (title) => {
    return title ? `${title} - pedroruviaro` : "pedroruviaro"
  },
})
</script>

<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>
