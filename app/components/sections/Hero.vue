<script setup lang="ts">
// Abertura: o texto e a ilustração (prédios saindo do arco da marca, com o celular na frente).
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
const { editing } = useRhSite()
const company = useRhCompany()
const facts = computed(() => templateParts(p.value.facts))
</script>

<template>
  <section class="a-w a-hero">
    <div>
      <RhText v-if="p.eyebrow || editing" tag="span" class="a-pill" path="eyebrow" :value="p.eyebrow" ph="Chamada (opcional)" />
      <TTitle tag="h1" path="title" :value="p.title" />
      <RhText tag="p" class="a-lead" path="text" :value="p.text" ph="Texto" ml />
      <div class="a-act">
        <TButton v-if="p.button" :link="p.link" class="a-btn" source="abertura">{{ company.text(p.button) }}</TButton>
        <TButton v-if="p.button2" :link="p.link2" class="a-btn a-btn--line" source="abertura">{{ company.text(p.button2) }}</TButton>
      </div>
      <ul v-if="facts.length" class="a-facts"><li v-for="f in facts" :key="f[0]"><TIcon :name="f[1]" />{{ company.text(f[0]) }}</li></ul>
    </div>
    <div class="a-art">
      <svg viewBox="0 0 620 600" role="img" :aria-label="p.imageAlt || 'Ilustração'">
        <defs>
          <linearGradient id="a-ceu" x1="0" y1="0" x2="0" y2="1"><stop stop-color="var(--b)" /><stop offset=".75" stop-color="var(--o)" /></linearGradient>
          <clipPath id="a-arco"><path d="M40 600V300a235 235 0 0 1 470 0V600ZM150 0h100v300H150Z" /></clipPath>
        </defs>
        <path d="M0 600V296a275 275 0 0 1 550 0V600Z" fill="var(--soft)" />
        <path d="M40 600V300a235 235 0 0 1 470 0V600Z" fill="url(#a-ceu)" />
        <circle cx="318" cy="196" r="44" fill="#ffd9a0" />
        <g v-if="p.image" clip-path="url(#a-arco)"><image :href="p.image" x="-450" y="-18" width="1151" height="648" /></g>
      </svg>
      <Phone />
    </div>
  </section>
</template>
