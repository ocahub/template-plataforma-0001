<script setup lang="ts">
// Documento (00066): o texto em vigor de um contrato da empresa publicado no site -
// política de privacidade, termos de uso. O contrato é escolhido no editor de páginas
// e editado em Contratos: uma versão nova aparece no site sem publicar o site de novo.
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
const { editing } = useRhSite()
</script>

<template>
  <section :id="p.anchor || undefined" class="a-sec" :class="{ 'a-bg-soft': p.tone === 'claro' }">
    <div class="a-wrap a-narrow">
      <SecHead v-if="p.title || p.eyebrow || editing" :p="{ eyebrow: p.eyebrow, title: p.title }" />
      <RhDocument :id="p.contract" :show-version="p.version !== 'nao'" class="a-document" :class="{ 'a-document--headed': p.title || editing }" />
    </div>
  </section>
</template>
