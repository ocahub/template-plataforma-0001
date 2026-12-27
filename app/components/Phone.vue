<script setup lang="ts">
// O celular ilustrativo da abertura: a agenda do dia e os pedidos.
const items = [
  { img: 'casa1', title: 'Apto na Barra Sul', day: 'Hoje', hour: '14h30' },
  { img: 'casa2', title: 'Casa em condomínio', day: 'Hoje', hour: '16h00' },
  { img: 'casa3', title: 'Apto no Centro', day: 'Amanhã', hour: '10h00' }
]
const quick = [['casa', 'Imóveis'], ['agenda', 'Agenda'], ['usuario', 'Clientes'], ['rede', 'Portais']] as const
</script>

<template>
  <div class="a-ph" role="img" aria-label="Tela ilustrativa: a agenda do corretor">
    <div class="a-ph__s" aria-hidden="true">
      <div class="a-ph__top">
        <div class="a-ph__st"><span>9:41</span><i /><span>5G</span></div>
        <strong>Olá, Marina</strong>Sua agenda de hoje
        <div class="a-ph__box">Visitas agendadas<b>3 visitas</b>Próxima às 14h30</div>
        <div class="a-ph__q"><span v-for="q in quick" :key="q[0]"><TIcon :name="q[0]" />{{ q[1] }}</span></div>
      </div>
      <div class="a-ph__li">
        <b>Próximas visitas</b>
        <div v-for="i in items" :key="i.img"><img :src="`/_template/img/${i.img}.webp`" alt="" loading="lazy"><span>{{ i.title }}<small>{{ i.day }}, <em>{{ i.hour }}</em></small></span></div>
        <span class="a-ph__more">Ver todas</span>
      </div>
    </div>
  </div>
</template>
