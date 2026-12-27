<script setup lang="ts">
// Um recurso em detalhe: título, texto e a lista do que ele faz, ao lado da ilustração (ou foto).
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
const company = useRhCompany()
const { editing } = useRhSite()
</script>

<template>
  <section :id="p.anchor || undefined" class="a-w a-fx" :class="{ 'a-fx--flip': p.side === 'esquerda' }">
    <div class="a-fx__t">
      <SecHead :p="p" left />
      <ul class="a-dl"><li v-for="(d, i) in p.items" :key="i"><TIcon name="check" /><div><RhText tag="h3" :path="`items.${i}.title`" :value="d.title" ph="Item" /><RhText v-if="d.text || editing" tag="p" :path="`items.${i}.text`" :value="d.text" ph="Detalhe (opcional)" ml /></div></li></ul>
      <TButton v-if="p.button" :link="p.link" class="a-btn a-btn--line" source="recurso">{{ company.text(p.button) }}</TButton>
    </div>
    <Mock :kind="p.visual" :image="p.image" />
  </section>
</template>
