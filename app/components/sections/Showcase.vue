<script setup lang="ts">
// Três recursos com foto e um cartão por cima, e uma linha de textos curtos.
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
const { editing } = useRhSite()
const company = useRhCompany()
</script>

<template>
  <section :id="p.anchor || undefined" class="a-w">
    <div class="a-feat">
      <SecHead :p="p" />
      <div class="a-g3">
        <article v-for="(c, i) in p.items" :key="i" class="a-card">
          <div class="a-card__h"><span class="a-ic"><TIcon :name="c.icon" /></span><div><RhText tag="h3" :path="`items.${i}.title`" :value="c.title" ph="Título" /><RhText tag="p" :path="`items.${i}.text`" :value="c.text" ph="Texto" ml /></div></div>
          <div class="a-pic" :class="{ 'a-pic--logo': c.logo }">
            <img v-if="c.image" :src="c.image" alt="" loading="lazy">
            <img v-if="c.logo" class="a-pic__logo" :src="c.logo" alt="" loading="lazy">
            <div v-if="c.cardTitle || editing" class="a-cd" aria-hidden="true">
              <span><RhText tag="b" :path="`items.${i}.cardTitle`" :value="c.cardTitle" ph="Cartão" /><RhText tag="small" :path="`items.${i}.cardText`" :value="c.cardText" ph="Detalhe" /></span>
              <span v-if="c.cardButton" class="a-cd__b">{{ company.text(c.cardButton) }}</span><i v-else class="mk-sw" />
            </div>
          </div>
        </article>
      </div>
      <div v-if="p.more?.length" class="a-g3 a-more"><div v-for="(m, i) in p.more" :key="i"><RhText tag="h3" :path="`more.${i}.title`" :value="m.title" ph="Título" /><RhText tag="p" :path="`more.${i}.text`" :value="m.text" ph="Texto" ml /></div></div>
      <p v-if="p.button" class="a-mid"><TButton :link="p.link" class="a-btn a-btn--line" source="recursos">{{ company.text(p.button) }}</TButton></p>
    </div>
  </section>
</template>
