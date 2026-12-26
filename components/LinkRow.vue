<script setup lang="ts">
import gsap from "gsap"

const props = defineProps<{ href: string; text: string }>()
const emit = defineEmits<{ press: [] }>()

const external = computed(() => props.href.startsWith("http"))

const root = useTemplateRef<HTMLAnchorElement>("root")
const fill = useTemplateRef<HTMLElement>("fill")
const label = useTemplateRef<HTMLElement>("label")

let active = false
let origin = "50% 50%"

function setActive(next: boolean, event?: PointerEvent) {
  if (next === active || !root.value) return
  active = next

  if (event && next) {
    const { left, top } = root.value.getBoundingClientRect()
    origin = `${event.clientX - left}px ${event.clientY - top}px`
  }

  const reduced = prefersReducedMotion()
  const options = {
    duration: reduced ? 0 : 0.5,
    ease: "power3.out",
    overwrite: "auto" as const,
  }
  // O preenchimento nasce do ponto tocado e volta para ele.
  gsap.fromTo(
    fill.value,
    next ? { clipPath: `circle(0% at ${origin})` } : {},
    { clipPath: `circle(${next ? 150 : 0}% at ${origin})`, ...options }
  )
  gsap.to(label.value, { color: next ? "#f8f8f8" : "#1c1c1c", ...options, duration: reduced ? 0 : 0.2 })
}

/** Aperta como borracha e volta quicando. */
function squeeze(pressed: boolean) {
  if (prefersReducedMotion()) return
  gsap.to(root.value, {
    scaleX: pressed ? 0.96 : 1,
    scaleY: pressed ? 0.9 : 1,
    duration: pressed ? 0.15 : 0.9,
    ease: pressed ? "power2.out" : "elastic.out(1.1, 0.4)",
    overwrite: "auto",
  })
}

function onDown(event: PointerEvent) {
  setActive(true, event)
  squeeze(true)
  emit("press")
}

function onUp(event: PointerEvent) {
  squeeze(false)
  if (event.pointerType !== "mouse") setActive(false)
}

function onLeave() {
  squeeze(false)
  setActive(false)
}

function onFocus() {
  if (root.value?.matches(":focus-visible")) setActive(true)
}

onBeforeUnmount(() => gsap.killTweensOf([root.value, fill.value, label.value]))
</script>

<template>
  <a
    ref="root"
    :href="href"
    :target="external ? '_blank' : undefined"
    :rel="external ? 'noopener' : undefined"
    class="row"
    @pointerenter="$event.pointerType === 'mouse' && setActive(true, $event)"
    @pointerleave="onLeave"
    @pointerdown="onDown"
    @pointerup="onUp"
    @pointercancel="onLeave"
    @focus="onFocus"
    @blur="setActive(false)"
  >
    <span ref="fill" class="fill" aria-hidden="true" />
    <span ref="label" data-label class="relative">{{ text }}</span>
  </a>
</template>

<style scoped>
.row {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  height: 48px;
  overflow: hidden;
  border-radius: 24px;
  background: var(--color-paper);
  color: var(--color-ink);
  font-weight: 500;
  letter-spacing: -0.02em;
  touch-action: manipulation;
  -webkit-tap-highlight-color: transparent;
}

.row:focus-visible {
  outline: 2px solid var(--color-paper);
  outline-offset: 3px;
}

.fill {
  position: absolute;
  inset: 0;
  background: var(--color-ink);
  clip-path: circle(0% at 50% 50%);
}
</style>
