<script setup lang="ts">
// Perguntas que abrem e fecham.
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
const { editing } = useRhSite()
</script>

<template>
  <section :id="p.anchor || undefined" class="a-w a-sec a-faq">
    <SecHead :p="p" left />
    <div><details v-for="(f, i) in p.items" :key="i" :open="editing || i === 0"><RhText tag="summary" :path="`items.${i}.q`" :value="f.q" ph="Pergunta" /><RhText tag="p" :path="`items.${i}.a`" :value="f.a" ph="Resposta" ml /></details></div>
  </section>
</template>
