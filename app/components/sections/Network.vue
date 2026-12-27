<script setup lang="ts">
// Destaque em duas metades: texto na cor da marca e uma foto com o logotipo por cima.
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
const company = useRhCompany()
</script>

<template>
  <section :id="p.anchor || undefined" class="a-w a-sp">
    <div class="a-net">
      <div><TTitle tag="h2" path="title" :value="p.title" /><RhText tag="p" path="text" :value="p.text" ph="Texto" ml /><TButton v-if="p.button" :link="p.link" class="a-btn a-btn--accent" source="destaque">{{ company.text(p.button) }}</TButton></div>
      <figure><img v-if="p.image" class="a-net__bg" :src="p.image" alt="" loading="lazy"><img v-if="p.logo" class="a-net__logo" :src="p.logo" :alt="company.text(p.caption)" loading="lazy"><figcaption v-if="p.caption">{{ company.text(p.caption) }}</figcaption></figure>
    </div>
  </section>
</template>
