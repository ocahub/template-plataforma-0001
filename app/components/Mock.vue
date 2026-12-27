<script setup lang="ts">
/** Telas ilustrativas dos recursos (o campo "Ilustração"). São desenhos, com dados de exemplo. */
const props = defineProps<{ kind?: string | null, image?: string | null }>()
const LABEL: Record<string, string> = {
  site: 'busca de imóveis no site', imovel: 'cadastro de um imóvel', condominio: 'condomínio e unidades', leads: 'lista de leads',
  agenda: 'agendamento da visita', equipe: 'equipe de corretores', pessoas: 'proprietários e clientes', portal: 'imóvel nos portais', dados: 'medição do site', conta: 'criação da conta'
}
const kind = computed(() => (props.kind && LABEL[props.kind] ? props.kind : 'site'))
const img = (n: string) => `/_template/img/${n}.webp`
</script>

<template>
  <img v-if="image" class="a-mk a-mk--img" :src="image" alt="" loading="lazy">
  <div v-else class="a-mk" role="img" :aria-label="`Tela ilustrativa: ${LABEL[kind]}`">
    <div class="a-mk__c" :data-kind="kind" aria-hidden="true">
      <template v-if="kind === 'site'">
        <div class="mk-row"><span class="mk-tag on">Comprar</span><span class="mk-tag">Alugar</span><span class="mk-tag">Temporada</span></div>
        <div class="mk-two"><span class="mk-in">Balneário Camboriú</span><span class="mk-in">3 quartos</span></div>
        <div class="mk-two"><figure v-for="c in [['casa1', 'Barra Sul', '128 m²'], ['casa3', 'Centro', '96 m²']]" :key="c[0]"><img :src="img(c[0]!)" alt="" loading="lazy"><b>{{ c[1] }}</b><small>{{ c[2] }}</small></figure></div>
      </template>
      <template v-else-if="kind === 'imovel'">
        <img class="mk-cover" :src="img('piscina')" alt="" loading="lazy">
        <div class="mk-line"><b>Casa com piscina</b><span class="mk-tag on">No site</span></div>
        <div class="mk-line" v-for="o in [['Venda', 'R$ 2.400.000'], ['Locação', 'R$ 12.000 por mês'], ['Temporada', 'Consulte']]" :key="o[0]"><span>{{ o[0] }}</span><b>{{ o[1] }}</b></div>
      </template>
      <template v-else-if="kind === 'condominio'">
        <img class="mk-cover" :src="img('barra-sul')" alt="" loading="lazy">
        <div class="mk-line"><b>Edifício Atlântico</b><small>3 unidades</small></div>
        <div class="mk-line" v-for="u in ['Apto 52', 'Apto 81', 'Cobertura']" :key="u"><span>{{ u }}</span><small>mesmo endereço e lazer</small></div>
      </template>
      <template v-else-if="kind === 'leads'">
        <div class="mk-row"><span class="mk-tag on">Novos</span><span class="mk-tag">Com visita</span><span class="mk-tag">Encerrados</span></div>
        <div v-for="l in [['Paula', 'Apto na Barra Sul', 'Formulário'], ['Contato pelo WhatsApp', 'Casa com piscina', 'WhatsApp'], ['Renato', 'Apto no Centro', 'Portal']]" :key="l[0]" class="mk-line"><span><b>{{ l[0] }}</b><small>{{ l[1] }}</small></span><span class="mk-tag">{{ l[2] }}</span></div>
      </template>
      <template v-else-if="kind === 'agenda'">
        <div class="mk-line"><b>Agendar visita</b><small>Apto na Barra Sul</small></div>
        <div class="mk-days"><span v-for="d in ['Seg', 'Ter', 'Qua', 'Qui', 'Sex']" :key="d" :class="{ on: d === 'Qui' }">{{ d }}</span></div>
        <div class="mk-two"><span class="mk-in">14h30</span><span class="mk-in">45 minutos</span></div>
        <span class="mk-btn">Confirmar</span>
      </template>
      <template v-else-if="kind === 'equipe'">
        <div v-for="c in [['Marina', 'CRECI no site', 'M'], ['Rafael', 'CRECI no site', 'R'], ['Helena', 'Só no painel', 'H']]" :key="c[0]" class="mk-line"><span class="mk-who"><i>{{ c[2] }}</i><span><b>{{ c[0] }}</b><small>{{ c[1] }}</small></span></span><span class="mk-tag" :class="{ on: c[1] !== 'Só no painel' }">Corretor</span></div>
      </template>
      <template v-else-if="kind === 'pessoas'">
        <div class="mk-line"><span class="mk-who"><i>L</i><span><b>Lúcia</b><small>Proprietária</small></span></span><TIcon name="escudo" /></div>
        <div class="mk-line"><span>Imóveis dela</span><b>2</b></div>
        <div class="mk-line"><span class="mk-who"><i>P</i><span><b>Paula</b><small>Cliente, veio do site</small></span></span><TIcon name="escudo" /></div>
        <div class="mk-line"><span>Aceite de privacidade</span><span class="mk-tag on">Registrado</span></div>
      </template>
      <template v-else-if="kind === 'portal'">
        <img class="mk-cover" :src="img('amanhecer')" alt="" loading="lazy">
        <div class="mk-line"><span><b>Mostrar no portal</b><small>Apto na Barra Sul</small></span><i class="mk-sw" /></div>
        <div class="mk-line"><span><b>Acervo do portal no meu site</b><small>Só os marcados</small></span><i class="mk-sw" /></div>
      </template>
      <template v-else-if="kind === 'dados'">
        <div class="mk-line"><b>Contatos pelo site</b><small>últimas semanas</small></div>
        <div class="mk-bars"><i v-for="h in [34, 48, 42, 61, 70, 92]" :key="h" :style="{ height: `${h}%` }" /></div>
        <div class="mk-row"><span class="mk-tag">Analytics</span><span class="mk-tag">Tag Manager</span><span class="mk-tag">Meta</span></div>
      </template>
      <template v-else>
        <div class="mk-line"><b>Sua conta</b><small>etapa 2 de 3</small></div>
        <span class="mk-in">Nome da imobiliária</span><span class="mk-in">CNPJ ou CPF</span><span class="mk-in">Seu e-mail</span><span class="mk-btn">Continuar</span>
      </template>
    </div>
  </div>
</template>
