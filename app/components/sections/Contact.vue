<script setup lang="ts">
// Fale conosco: os canais (de Loja › Contatos do site) e o formulário que abre o WhatsApp ou o e-mail.
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
const company = useRhCompany()
const v = computed(() => company.values.value)
</script>

<template>
  <section class="a-w a-sec a-ct">
    <div>
      <SecHead :p="p" left />
      <ul class="a-ch">
        <li v-if="v.whatsapp"><span class="a-ic"><TIcon name="chat" /></span><div><h3>WhatsApp</h3><RhWhatsappButton source="contato" :message="company.text(p.message)">{{ v.whatsapp }}</RhWhatsappButton></div></li>
        <li v-if="v.email"><span class="a-ic"><TIcon name="email" /></span><div><h3>E-mail</h3><a :href="`mailto:${v.email}`" @click="rhTrack('contact', { method: 'email', origem: 'contato' })">{{ v.email }}</a></div></li>
        <li v-if="p.supportText"><span class="a-ic"><TIcon name="usuario" /></span><div><RhText tag="h3" path="supportTitle" :value="p.supportTitle" ph="Já é cliente?" /><TButton :link="p.supportLink" source="contato">{{ company.text(p.supportText) }}</TButton></div></li>
      </ul>
    </div>
    <LeadForm :p="p" source="fale-conosco" />
  </section>
</template>
