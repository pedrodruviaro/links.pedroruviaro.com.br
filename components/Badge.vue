<script setup lang="ts">
import gsap from "gsap"

/** O selo giratório de pedroruviaro.com.br. */
const ring = useTemplateRef<SVGGElement>("ring")
const id = useId()

let spin: gsap.core.Tween | undefined

/** Acelera o giro por um instante, em resposta a um toque. */
function boost() {
  if (!spin) return
  gsap
    .timeline({ defaults: { overwrite: true } })
    .to(spin, { timeScale: 9, duration: 0.25, ease: "power2.out" })
    .to(spin, { timeScale: 1, duration: 1.4, ease: "power2.inOut" })
}

onMounted(() => {
  if (prefersReducedMotion()) return
  spin = gsap.to(ring.value, {
    rotation: 360,
    svgOrigin: "100 100",
    duration: 24,
    ease: "none",
    repeat: -1,
  })
})

onBeforeUnmount(() => {
  gsap.killTweensOf(spin ?? null)
  spin?.kill()
})

defineExpose({ boost })
</script>

<template>
  <svg viewBox="0 0 200 200" class="block" aria-hidden="true">
    <circle cx="100" cy="100" r="100" class="fill-moss" />
    <g ref="ring">
      <path
        :id="id"
        d="M100,100 m-76,0 a76,76 0 1,1 152,0 a76,76 0 1,1 -152,0"
        fill="none"
      />
      <text class="fill-paper text-[12.5px] font-medium uppercase">
        <textPath :href="`#${id}`" textLength="474" lengthAdjust="spacing">
          Pedro Ruviaro • Desenvolvedor Full Stack •
        </textPath>
      </text>
    </g>
    <circle cx="100" cy="100" r="56" class="fill-none stroke-paper/60" />
    <path
      transform="translate(45 45) scale(2.2)"
      d="M14 33 21 17M28 18l8 7-8 7"
      class="fill-none stroke-paper"
      stroke-width="3"
      stroke-linecap="round"
      stroke-linejoin="round"
    />
  </svg>
</template>
