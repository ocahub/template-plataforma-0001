<script setup lang="ts">
// Etapas em arcos, ligadas por uma linha.
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
const company = useRhCompany()
</script>

<template>
  <section :id="p.anchor || undefined" class="a-w a-sec">
    <SecHead :p="p" />
    <ol class="a-g3 a-stp">
      <li v-for="(s, i) in p.items" :key="i"><span class="a-ci"><TIcon :name="s.icon" /></span><RhText tag="h3" :path="`items.${i}.title`" :value="s.title" ph="Etapa" /><RhText tag="p" :path="`items.${i}.text`" :value="s.text" ph="Texto" ml /></li>
    </ol>
    <p v-if="p.button" class="a-mid"><TButton :link="p.link" class="a-btn a-btn--line" source="etapas">{{ company.text(p.button) }}</TButton></p>
  </section>
</template>
