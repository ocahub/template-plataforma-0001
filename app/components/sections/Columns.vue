<script setup lang="ts">
// Colunas de texto com ícone, em fundo suave ou branco.
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
</script>

<template>
  <section :id="p.anchor || undefined" class="a-w" :class="{ 'a-sec': p.tone === 'branco' }">
    <div :class="{ 'a-feat': p.tone !== 'branco' }">
      <SecHead :p="p" />
      <div class="a-g3 a-cols"><div v-for="(c, i) in p.items" :key="i"><span class="a-ic"><TIcon :name="c.icon" /></span><RhText tag="h3" :path="`items.${i}.title`" :value="c.title" ph="Título" /><RhText tag="p" :path="`items.${i}.text`" :value="c.text" ph="Texto" ml /></div></div>
    </div>
  </section>
</template>
