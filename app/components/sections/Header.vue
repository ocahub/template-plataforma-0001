<script setup lang="ts">
// Faixa fina, marca, menu, "Entrar" e o botão. "Blog" só aparece quando há post no ar.
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
const { editing } = useRhSite()
const company = useRhCompany()
const blog = useRhBlogInfo()
const route = useRoute()
const open = ref(false)
watch(() => route.fullPath, () => { open.value = false })
const menu = computed(() => ((p.value.menu ?? []) as { label: string, link: string }[]).filter(m => m.link !== '/blog' || blog.enabled || editing.value))
const on = (link: string) => link !== '/' && (route.path === link || route.path.startsWith(`${link}/`))
</script>

<template>
  <div class="a-top">
    <div v-if="p.topbar || editing" class="a-bar"><div class="a-w"><RhText tag="span" path="topbar" :value="p.topbar" ph="Faixa de cima (opcional)" /><RhText tag="span" path="topbarRight" :value="p.topbarRight" ph="À direita (opcional)" /></div></div>
    <header class="a-w a-nav" @keydown.esc="open = false">
      <NuxtLink to="/" class="a-nav__brand" aria-label="Início"><BrandMark /></NuxtLink>
      <nav id="menu" class="a-menu" :class="{ 'a-menu--open': open }" aria-label="Principal">
        <TButton v-for="(m, i) in menu" :key="i" :link="m.link" :class="{ on: on(m.link) }" source="menu">{{ company.text(m.label) }}</TButton>
        <TButton v-if="p.loginLabel" :link="p.loginLink" class="a-menu__in" source="menu">{{ company.text(p.loginLabel) }}</TButton>
      </nav>
      <TButton v-if="p.loginLabel" :link="p.loginLink" class="a-nav__in" source="menu">{{ company.text(p.loginLabel) }}</TButton>
      <TButton v-if="p.button" :link="p.link" class="a-btn a-nav__cta" source="menu">{{ company.text(p.button) }}</TButton>
      <button type="button" class="a-burger" aria-controls="menu" :aria-expanded="open" :aria-label="open ? 'Fechar menu' : 'Abrir menu'" @click="open = !open"><TIcon :name="open ? 'fechar' : 'menu'" /></button>
    </header>
  </div>
</template>
