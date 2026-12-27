<script setup lang="ts">
/**
 * Formulário de contato (demonstração, orçamento): não guarda nada no servidor. Ao enviar,
 * abre o WhatsApp da empresa (ou o e-mail, sem WhatsApp) com a mensagem já escrita, e o
 * envio conta como lead no Analytics/Meta (generate_lead, método "formulario").
 */
const props = withDefaults(defineProps<{ p: Record<string, any>, source?: string, light?: boolean }>(), { source: 'formulario', light: false })
const { editing } = useRhSite()
const company = useRhCompany()
const form = reactive({ name: '', company: '', email: '', phone: '', segment: '', topic: '', message: '', ok: false })
const topics = computed(() => templateList(props.p.formTopics))
const segments = computed(() => templateList(props.p.formSegments))
const sent = ref(false)
const channel = computed(() => (company.values.value.whatsapp ? 'whatsapp' : company.values.value.email ? 'email' : ''))

function submit() {
  if (editing.value) return
  const lines = [
    company.text(props.p.formIntro) || 'Olá! Vim pelo site.',
    `Nome: ${form.name}`,
    form.company && `Empresa: ${form.company}`,
    `E-mail: ${form.email}`,
    form.phone && `WhatsApp: ${form.phone}`,
    form.segment && `Segmento: ${form.segment}`,
    form.topic && `Assunto: ${form.topic}`,
    form.message && `Mensagem: ${form.message}`
  ].filter(Boolean).join('\n')
  rhTrack('generate_lead', { method: 'formulario', origem: props.source, assunto: form.topic || undefined })
  const wa = company.whatsappUrl(lines)
  const email = company.values.value.email
  const url = wa || (email ? `mailto:${email}?subject=${encodeURIComponent(form.topic || 'Contato pelo site')}&body=${encodeURIComponent(lines)}` : '')
  if (url) window.open(url, '_blank', 'noopener')
  sent.value = true
}
</script>

<template>
  <form class="a-form" :class="{ 'a-form--light': light }" @submit.prevent="submit">
    <RhText tag="h3" path="formTitle" :value="p.formTitle" ph="Título do formulário" />
    <div class="a-two">
      <label class="a-f">Nome<input v-model="form.name" required placeholder="Seu nome" autocomplete="name"></label>
      <label class="a-f">Empresa<input v-model="form.company" placeholder="Nome da empresa" autocomplete="organization"></label>
    </div>
    <div class="a-two">
      <label class="a-f">E-mail<input v-model="form.email" type="email" required placeholder="voce@empresa.com.br" autocomplete="email"></label>
      <label class="a-f">WhatsApp<input v-model="form.phone" placeholder="(00) 00000-0000" autocomplete="tel"></label>
    </div>
    <div :class="{ 'a-two': segments.length && topics.length }">
      <label v-if="segments.length" class="a-f">Segmento<select v-model="form.segment"><option value="" disabled>Escolha</option><option v-for="s in segments" :key="s">{{ s }}</option></select></label>
      <label v-if="topics.length" class="a-f"><RhText path="formTopicsLabel" :value="p.formTopicsLabel" ph="Assunto" /><select v-model="form.topic"><option value="" disabled>Escolha</option><option v-for="t in topics" :key="t">{{ t }}</option></select></label>
    </div>
    <p v-if="editing" class="a-hint">Assuntos e segmentos: um por linha, no painel ao lado.</p>
    <label v-if="p.formMessage !== 'nao'" class="a-f">Mensagem<textarea v-model="form.message" rows="3" placeholder="Conte um pouco do seu negócio" /></label>
    <label class="a-check"><input v-model="form.ok" type="checkbox" required> <RhText path="formConsent" :value="p.formConsent" ph="Concordo com o uso dos meus dados para o contato." /></label>
    <button class="a-btn a-btn--primary a-btn--full" type="submit"><RhText path="formButton" :value="p.formButton" ph="Enviar" /></button>
    <p v-if="sent" class="a-ok" role="status">{{ channel === 'whatsapp' ? 'Abrimos o WhatsApp com a sua mensagem. É só tocar em enviar.' : channel === 'email' ? 'Abrimos o seu e-mail com a mensagem pronta. É só enviar.' : 'Obrigado! Entraremos em contato.' }}</p>
    <p v-else class="a-form__note">{{ channel === 'whatsapp' ? 'Ao enviar, abrimos o WhatsApp com a sua mensagem.' : channel === 'email' ? 'Ao enviar, abrimos o seu e-mail com a mensagem.' : '' }}</p>
  </form>
</template>
