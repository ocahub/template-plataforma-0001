<script setup lang="ts">
// A marca: a imagem do cabeçalho (ou a clara, no fundo escuro); sem ela, o logotipo ou o nome da loja.
const props = withDefaults(defineProps<{ light?: boolean }>(), { light: false })
const { global } = useRhSite()
const store = useRhStore()
const company = useRhCompany()
const p = computed(() => (global('header')?.props ?? {}) as Record<string, any>)
const logo = computed(() => (props.light && p.value.logoLight) || p.value.logoImage || store.value?.logoUrl || '')
const name = computed(() => company.text(p.value.logo) || store.value?.name || '')
</script>

<template>
  <img v-if="logo" class="a-logo" :src="logo" :alt="name">
  <span v-else class="a-logo a-logo--text">{{ name }}</span>
</template>
