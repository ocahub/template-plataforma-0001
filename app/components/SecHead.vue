<script setup lang="ts">
// O topo de uma seção: título (com *destaque*) e um texto opcional.
withDefaults(defineProps<{ p: Record<string, any>, h1?: boolean, left?: boolean }>(), { h1: false, left: false })
const { editing } = useRhSite()
</script>

<template>
  <div class="a-head" :class="{ 'a-head--left': left }">
    <TTitle :tag="h1 ? 'h1' : 'h2'" path="title" :value="p.title" />
    <RhText v-if="p.text || editing" tag="p" class="a-lead a-pre" path="text" :value="p.text" ph="Texto (opcional)" ml />
  </div>
</template>
