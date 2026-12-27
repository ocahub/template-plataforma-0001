<script setup lang="ts">
// Texto corrido (política de privacidade, termos, uma página simples): título e parágrafos.
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
</script>

<template>
  <section :id="p.anchor || undefined" class="a-sec" :class="{ 'a-bg-soft': p.tone === 'claro' }">
    <div class="a-wrap a-narrow">
      <SecHead :p="{ eyebrow: p.eyebrow, title: p.title }" />
      <RhText tag="div" class="a-pre a-paras" path="text" :value="p.text" ph="Texto" ml />
    </div>
  </section>
</template>
