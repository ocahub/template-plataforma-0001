<script setup lang="ts">
// Topo das páginas internas: fundo suave com o arco, título, texto, botão e atalhos.
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
const company = useRhCompany()
const links = computed(() => templateLines(p.value.links))
</script>

<template>
  <section class="a-w">
    <div class="a-ph0">
      <SecHead :p="p" h1 left />
      <TButton v-if="p.button" :link="p.link" class="a-btn" source="topo">{{ company.text(p.button) }}</TButton>
      <nav v-if="links.length" class="a-chips" aria-label="Nesta página"><a v-for="l in links" :key="l.link" :href="l.link">{{ company.text(l.label) }}</a></nav>
      <svg class="a-ph0__arc" viewBox="0 0 52 52" aria-hidden="true"><path fill="currentColor" d="M0 52V26a26 26 0 0 1 52 0V52H45V26a19 19 0 0 0-38 0V52Z" /><path fill="currentColor" d="M11 52V26a15 15 0 0 1 30 0V52H35V26a9 9 0 0 0-18 0V52Z" /><path fill="currentColor" d="M21 35h10v17H21z" /><circle cx="26" cy="26" r="5" fill="var(--o)" /></svg>
    </div>
  </section>
</template>
