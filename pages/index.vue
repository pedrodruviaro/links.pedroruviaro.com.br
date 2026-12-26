<script setup lang="ts">
import gsap from "gsap"
import { DrawSVGPlugin } from "gsap/DrawSVGPlugin"
import { links } from "~/constants/links"

gsap.registerPlugin(DrawSVGPlugin)

useSeoMeta({
  title: "Links",
  description: "Conheça meus links e me acompanhe nas redes sociais.",
  ogTitle: "Pedro Ruviaro - Links",
  ogDescription: "Conheça meus links e me acompanhe nas redes sociais.",
})

const name = "Pedro Ruviaro"

const page = useTemplateRef<HTMLElement>("page")
const badge = useTemplateRef("badge")

let context: gsap.Context | undefined
let intro: gsap.core.Timeline | undefined
const hurry = () => intro?.timeScale(3)

/** Posição do elemento dentro da página, sem depender da rolagem. */
function boxOf(element: Element) {
  const parent = page.value!.getBoundingClientRect()
  const { left, top, width, height } = element.getBoundingClientRect()
  return { left: left - parent.left, top: top - parent.top, width, height }
}

/** O que continua se mexendo depois da abertura. */
function idle() {
  gsap.to("[data-zoom]", {
    scale: 1.06,
    duration: 7,
    ease: "sine.inOut",
    repeat: -1,
    yoyo: true,
  })
  gsap.to("[data-badge]", {
    y: -7,
    rotation: 8,
    duration: 2.6,
    ease: "sine.inOut",
    repeat: -1,
    yoyo: true,
  })
  gsap.to("[data-arrow]", {
    y: 8,
    rotation: -4,
    transformOrigin: "50% 0%",
    duration: 1.4,
    ease: "sine.inOut",
    repeat: -1,
    yoyo: true,
  })
}

/** Espera no máximo `ms`: rede lenta não pode prender a abertura. */
const within = (ms: number, promise: Promise<unknown>) =>
  Promise.race([
    promise.catch(() => {}),
    new Promise((resolve) => setTimeout(resolve, ms)),
  ])

/**
 * Símbolo -> card -> página, em um movimento só: o "/>" se desenha no centro,
 * o card se abre a partir dele, a moldura cresce até virar o fundo, a foto sobe
 * até a borda e o nome desce para cima dos links.
 */
function playIntro(root: HTMLElement) {
  const select = gsap.utils.selector(page.value)
  const [frame] = select("[data-frame]")
  const [photo] = select("[data-photo]")
  const [title] = select("h1")
  const [mark] = select("[data-mark]")
  const strokes = select("[data-mark] path")

  // Primeiro o card (o CSS de .intro), depois a página pronta.
  const cardFrame = boxOf(frame!)
  const cardPhoto = boxOf(photo!)
  root.classList.remove("intro")
  const pagePhoto = boxOf(photo!)
  const pageFrame = boxOf(frame!)
  const pageTitle = boxOf(title!)

  const stripTop = cardPhoto.top + cardPhoto.height
  const strip = cardFrame.top + cardFrame.height - stripTop
  const cardTitle = {
    scale: cardPhoto.width / pageTitle.width,
    x: cardPhoto.left + cardPhoto.width / 2 - (pageTitle.left + pageTitle.width / 2),
    y: stripTop + strip / 2 - (pageTitle.top + pageTitle.height / 2),
  }

  gsap.set(page.value, { backgroundColor: "#1c1c1c" })
  gsap.set(frame!, { ...cardFrame, right: "auto", bottom: "auto", borderRadius: 24, backgroundColor: "#5f935d", "--shade": 0 })
  gsap.set(photo!, { ...cardPhoto, borderRadius: 16, "--fade": "100%" })
  gsap.set(title!, { ...cardTitle, color: "#1c1c1c" })

  // O símbolo começa grande, no centro do card, e depois vai para o lado do nome.
  const markBox = boxOf(mark!)
  const markStart = {
    scale: 76 / markBox.width,
    x: (cardFrame.left + cardFrame.width / 2 - (markBox.left + markBox.width / 2)) / cardTitle.scale,
    y: (cardFrame.top + cardFrame.height / 2 - (markBox.top + markBox.height / 2)) / cardTitle.scale,
  }
  gsap.set(mark!, { ...markStart, color: "#f8f8f8" })
  // A ponta redonda do traço apareceria como um ponto antes da hora.
  gsap.set([strokes, select("[data-tip]")], { opacity: 0 })

  // Tocar na tela acelera a abertura; não pode abrir um link ainda invisível.
  gsap.set(select("nav"), { pointerEvents: "none" })

  let photoReady = false
  const image = select<HTMLImageElement>("[data-zoom]")[0]!
  within(3000, image.decode()).then(() => {
    photoReady = true
    intro?.play()
  })

  intro = gsap
    .timeline({ defaults: { ease: "expo.out" }, onComplete: removeHurry })
    // 0. O símbolo se desenha enquanto a foto carrega
    .set(strokes, { opacity: 1, stagger: 0.22 }, 0.1)
    .from(strokes, { drawSVG: "0%", duration: 0.5, ease: "power2.inOut", stagger: 0.22 }, 0.1)
    .call(() => void (photoReady || intro?.pause()), undefined, 0.95)
    // 1. O card se abre a partir dele
    .addLabel("card", 1)
    .from(frame!, { scale: 0, rotation: -10, duration: 0.95, ease: "back.out(1.25)" }, "card")
    .fromTo(
      photo!,
      { clipPath: "inset(50% 50% 50% 50% round 16px)" },
      { clipPath: "inset(0% 0% 0% 0% round 16px)", duration: 0.95 },
      "card+=0.18"
    )
    .from(select("[data-zoom]"), { scale: 1.5, duration: 1.7 }, "card+=0.18")
    .to(mark!, { x: 0, y: 0, scale: 1, duration: 0.9, ease: "expo.inOut" }, "card")
    .to(mark!, { color: "#1c1c1c", duration: 0.25, ease: "none" }, "card+=0.4")
    .from(select("[data-letter]"), { yPercent: 115, duration: 0.8, stagger: 0.025 }, "card+=0.5")
    .set(mark!, { clearProps: "color" }, "card+=1.6")
    .set(photo!, { clearProps: "clipPath" }, "card+=1.6")
    // 2. O card vira a página
    .addLabel("open", "card+=1.75")
    .to(
      frame!,
      { ...pageFrame, borderRadius: 0, backgroundColor: "#4c764a", "--shade": 0.42, duration: 1.05, ease: "expo.inOut" },
      "open"
    )
    .to(
      photo!,
      { ...pagePhoto, borderRadius: 0, "--fade": "48%", duration: 1.15, ease: "expo.inOut" },
      "open+=0.04"
    )
    .to(
      title!,
      { x: 0, y: 0, scale: 1, duration: 1.15, ease: "expo.inOut" },
      "open+=0.08"
    )
    .to(title!, { color: "#f8f8f8", duration: 0.3, ease: "none" }, "open+=0.25")
    // 3. Os links nascem como gotas e se abrem em pílulas
    .addLabel("links", "open+=0.62")
    .set(select("nav"), { clearProps: "pointerEvents" }, "links+=0.5")
    .from(select("[data-bio]"), { opacity: 0, y: 14, duration: 0.7 }, "links")
    .from(select("li"), { y: 150, duration: 0.95, ease: "back.out(1.3)", stagger: 0.055 }, "links")
    .from(select("li"), { opacity: 0, duration: 0.15, ease: "none", stagger: 0.055 }, "links")
    .fromTo(
      select("li"),
      { clipPath: "inset(0px calc(50% - 24px) round 24px)" },
      { clipPath: "inset(0px calc(0% - 0px) round 24px)", duration: 0.9, stagger: 0.055, clearProps: "clipPath" },
      "links+=0.22"
    )
    .from(select("[data-label]"), { opacity: 0, y: 14, duration: 0.6, stagger: 0.055 }, "links+=0.36")
    // 4. Adesivos
    .from(
      select("[data-badge]"),
      { scale: 0, rotation: -160, duration: 1.1, ease: "elastic.out(1, 0.6)" },
      "links+=0.6"
    )
    .from(select("[data-tail]"), { drawSVG: "0%", duration: 0.7, ease: "power2.inOut" }, "links+=0.45")
    .set(select("[data-tip]"), { opacity: 1 }, "links+=1.05")
    .from(select("[data-tip]"), { drawSVG: "50% 50%", duration: 0.35, ease: "back.out(2)" }, "links+=1.05")
    // Devolve o layout ao CSS e segue em movimento.
    .set([page.value, frame!, photo!, title!], { clearProps: "all" })
    .call(() => context?.add(idle))
}

function removeHurry() {
  window.removeEventListener("pointerdown", hurry)
}

onMounted(async () => {
  const root = document.documentElement
  if (prefersReducedMotion()) return
  context = gsap.context(() => {}, page.value!)
  // A classe vem do script em app.vue; sem ela a página já está visível.
  if (!root.classList.contains("intro")) return context.add(idle)

  clearTimeout((window as { __introFallback?: number }).__introFallback)
  // As posições dependem da largura do nome, então a fonte vem primeiro.
  await within(1500, document.fonts.load('600 40px "Inter Variable"'))
  if (!page.value) return
  context.add(() => playIntro(root))
  window.addEventListener("pointerdown", hurry)
})

onBeforeUnmount(() => {
  removeHurry()
  context?.revert()
})
</script>

<template>
  <main ref="page" class="page">
    <div data-frame class="frame" />

    <div data-photo class="photo">
      <img
        data-zoom
        src="/pedro-ruviaro.webp"
        alt="Retrato de Pedro Ruviaro sorrindo, de camiseta verde"
        width="607"
        height="607"
        fetchpriority="high"
      />
    </div>

    <svg data-arrow class="arrow" viewBox="0 0 100 100" aria-hidden="true">
      <path data-tail d="M6 34C18 4 54 4 52 30 50 54 18 50 24 27 31 2 84 10 80 82" />
      <path data-tip d="M62 66 80 86 95 63" />
    </svg>

    <div class="content">
      <h1 :aria-label="name">
        <span class="letters" aria-hidden="true">
          <span v-for="(letter, i) in name" :key="i" data-letter>{{ letter }}</span>
        </span>
        <svg data-mark viewBox="12 14.5 26 21" aria-hidden="true">
          <path d="M14 33 21 17" />
          <path d="M28 18l8 7-8 7" />
        </svg>
      </h1>

      <p data-bio>Desenvolvedor Full Stack · Rio Grande do Sul, Brasil</p>

      <nav aria-label="Links">
        <ul>
          <li v-for="link in links" :key="link.href">
            <LinkRow v-bind="link" @press="badge?.boost()" />
          </li>
        </ul>
        <Badge ref="badge" data-badge class="badge" />
      </nav>
    </div>
  </main>
</template>

<style scoped>
.page {
  --photo-height: max(100vw, 100svh - 330px);

  position: relative;
  isolation: isolate;
  width: 100%;
  min-height: 100svh;
  overflow: hidden;
  background: var(--color-moss-deep);
  color: var(--color-paper);
}

.frame {
  --shade: 0.42;

  position: absolute;
  z-index: -2;
  inset: 0;
  overflow: hidden;
  background: linear-gradient(rgb(0 0 0 / 0) 35%, rgb(0 0 0 / var(--shade))) var(--color-moss-deep);
}

/* A foto se dissolve no verde a partir de --fade. */
.photo {
  --fade: 48%;

  position: absolute;
  z-index: -1;
  top: 0;
  left: 0;
  width: 100%;
  height: var(--photo-height);
  overflow: hidden;
  mask-image: linear-gradient(#000 var(--fade), transparent);
}

.photo img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: 45% 0%;
}

.arrow {
  position: absolute;
  top: calc(var(--photo-height) * 0.2);
  left: 14px;
  width: 78px;
  overflow: visible;
  fill: none;
  stroke: var(--color-leaf);
  stroke-width: 7;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.content {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-end;
  min-height: 100svh;
  padding: 57vw 16px max(20px, env(safe-area-inset-bottom));
}

h1 {
  display: flex;
  align-items: center;
  gap: 0.12em;
  font-size: clamp(34px, 10.4vw, 44px);
  font-weight: 600;
  line-height: 1;
  letter-spacing: -0.055em;
  white-space: nowrap;
}

.letters {
  display: block;
  padding: 0.05em 0.06em 0.05em 0;
  overflow: hidden;
}

.letters > span {
  display: inline-block;
  white-space: pre;
}

h1 svg {
  width: 0.92em;
  overflow: visible;
  fill: none;
  stroke: currentColor;
  stroke-width: 3.6;
  stroke-linecap: round;
  stroke-linejoin: round;
}

[data-bio] {
  margin-top: 6px;
  font-size: clamp(12px, 3.6vw, 14px);
  line-height: 20px;
  text-align: center;
  text-wrap: balance;
}

nav {
  position: relative;
  width: 100%;
  margin-top: 16px;
}

ul {
  display: grid;
  gap: 8px;
}

/* Adesivo: fica por cima, mas quem recebe o toque é o link. */
.badge {
  position: absolute;
  right: -10px;
  bottom: -12px;
  width: 84px;
  pointer-events: none;
}

/* Desktop: a mesma tela de celular, centralizada. */
@media (width >= 600px) {
  .page {
    --photo-height: 480px;
    --card-center: 390px;

    width: 420px;
    min-height: 780px;
    margin: max(24px, 50svh - 390px) auto;
    border-radius: 32px;
  }

  .content {
    min-height: 780px;
    padding-top: 250px;
  }
}

/* Medidas do card; tudo fica oculto até o GSAP assumir (ver app.vue). */
:global(.intro .page) {
  --card-width: min(74vw, 300px);
  --card-top: calc(var(--card-center, 50svh) - var(--card-width) * 0.625);

  background: var(--color-ink);
}

:global(.intro .content),
:global(.intro .arrow),
:global(.intro .frame),
:global(.intro .photo) {
  visibility: hidden;
}

:global(.intro .frame) {
  --shade: 0;

  inset: var(--card-top) auto auto calc(50% - var(--card-width) / 2);
  width: var(--card-width);
  height: calc(var(--card-width) * 1.25);
  border-radius: 24px;
  background-color: var(--color-moss);
}

:global(.intro .photo) {
  --fade: 100%;

  top: calc(var(--card-top) + var(--card-width) * 0.046);
  left: calc(50% - var(--card-width) * 0.454);
  width: calc(var(--card-width) * 0.908);
  height: calc(var(--card-width) * 0.94);
  border-radius: 16px;
}

</style>
