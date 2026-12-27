<script setup lang="ts">
// Fechamento: a chamada final com a ilustração, as colunas de links, os contatos e a linha legal.
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
const store = useRhStore()
const company = useRhCompany()
const blog = useRhBlogInfo()
const v = computed(() => company.values.value)
const route = useRoute()
const links = (t: string) => templateLines(t).filter(l => l.link !== '/blog' || blog.enabled)
// Na página de contratação a chamada final sobra.
const cta = computed(() => p.value.ctaTitle && route.path !== p.value.ctaLink)
</script>

<template>
  <footer class="a-w a-end">
    <div v-if="cta" class="a-cta"><img v-if="p.ctaImage" :src="p.ctaImage" alt="" loading="lazy"><div><TTitle tag="h2" path="ctaTitle" :value="p.ctaTitle" /><RhText tag="p" path="ctaText" :value="p.ctaText" ph="Texto" /></div><TButton :link="p.ctaLink" class="a-btn a-btn--accent" source="fechamento">{{ company.text(p.ctaButton) }}</TButton></div>
    <div class="a-ft">
      <div><BrandMark light /><RhText tag="p" path="about" :value="p.about" ph="Sobre" ml /></div>
      <nav v-for="(c, i) in p.columns" :key="i" :aria-label="c.title"><h3>{{ company.text(c.title) }}</h3><TButton v-for="l in links(c.links)" :key="l.label" :link="l.link" source="rodape">{{ company.text(l.label) }}</TButton></nav>
      <div><h3>Contato</h3><RhWhatsappButton v-if="v.whatsapp" source="rodape">{{ v.whatsapp }}</RhWhatsappButton><a v-if="v.email" :href="`mailto:${v.email}`" @click="rhTrack('contact', { method: 'email', origem: 'rodape' })">{{ v.email }}</a></div>
    </div>
    <div class="a-cp"><span>© {{ new Date().getFullYear() }} {{ store?.name }}<template v-if="p.note"> · {{ company.text(p.note) }}</template></span><span><TButton v-for="l in links(p.legal)" :key="l.label" :link="l.link" source="rodape">{{ company.text(l.label) }}</TButton><RhCookiePreferences /></span></div>
  </footer>
</template>
