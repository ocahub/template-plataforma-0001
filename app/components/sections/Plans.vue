<script setup lang="ts">
/**
 * Os planos publicados na plataforma (nome, preço e o que inclui), lidos ao abrir a página:
 * mudou no painel, mudou aqui. Sem plano publicado, mostra o texto de reserva e o contato.
 */
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
const { editing } = useRhSite()
interface Plan { id: string, name: string, description: string, monthlyFee: number, adhesionAmount?: number, features: { name: string }[], quotas: Record<string, number>, includedUsers: number, diskQuotaGb: number, diskQuotaMb?: number }
const plans = ref<Plan[]>([])
const state = ref<'loading' | 'ok' | 'empty'>('loading')
const brl = (v: number) => v.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' })
const QUOTAS: [string, string, string][] = [['imob:MaxProperties', 'imóvel', 'imóveis'], ['imob:MaxBrokers', 'corretor', 'corretores']]
function items(pl: Plan) {
  const out: string[] = []
  for (const [key, one, many] of QUOTAS) {
    const n = pl.quotas?.[key]
    if (n) out.push(n === -1 ? `${many[0]!.toUpperCase()}${many.slice(1)} sem limite` : `Até ${n} ${n === 1 ? one : many}`)
  }
  out.push(...templatePlanFeatures(pl.features, p.value.names))
  if (pl.includedUsers > 0) out.push(`${pl.includedUsers} ${pl.includedUsers === 1 ? 'usuário' : 'usuários'} no painel`)
  const mb = pl.diskQuotaMb ?? pl.diskQuotaGb * 1024
  if (mb > 0) out.push(`${mb < 1024 ? `${mb} MB` : `${(mb / 1024).toLocaleString('pt-BR', { maximumFractionDigits: 1 })} GB`} para fotos e arquivos`)
  return out
}
onMounted(async () => {
  const api = String(p.value.apiBase || '').replace(/\/+$/, '')
  if (!api || editing.value) { state.value = 'empty'; return }
  try {
    const r = await fetch(`${api}/api/v1/public/modules/${encodeURIComponent(p.value.module || '')}`)
    plans.value = r.ok ? ((await r.json()).plans ?? []) : []
  } catch { plans.value = [] }
  state.value = plans.value.length ? 'ok' : 'empty'
  if (plans.value.length) rhTrack('view_item_list', { item_list_name: 'planos', items: plans.value.map(x => ({ item_id: x.id, item_name: x.name, price: x.monthlyFee })) })
})
const select = (x: Plan) => rhTrack('select_item', { item_list_name: 'planos', items: [{ item_id: x.id, item_name: x.name, price: x.monthlyFee }] })
</script>

<template>
  <section :id="p.anchor || 'planos'" class="a-w a-sec">
    <SecHead :p="p" />
    <div class="a-plans" aria-live="polite">
      <template v-if="state === 'ok'">
        <article v-for="x in plans" :key="x.id" class="a-plan">
          <h3>{{ x.name }}</h3>
          <p class="price">{{ brl(x.monthlyFee) }} <small>por mês</small></p>
          <p class="a-muted">{{ x.adhesionAmount ? `Adesão de ${brl(x.adhesionAmount)}` : 'Sem taxa de adesão' }}</p>
          <ul><li v-for="t in items(x)" :key="t"><TIcon name="check" />{{ t }}</li></ul>
          <NuxtLink class="a-btn a-btn--full" :to="`${p.signup || '/contrate'}?plano=${x.id}`" @click="select(x)">Contratar o {{ x.name }}</NuxtLink>
        </article>
      </template>
      <p v-else-if="state === 'loading'" class="a-muted a-plans__w">Carregando os planos…</p>
      <article v-else class="a-plan a-plan--empty"><RhText tag="p" class="a-lead" path="emptyText" :value="p.emptyText" ph="Sem planos publicados: texto" /><TButton :link="p.emptyLink" class="a-btn a-btn--full" source="planos">Falar com a gente</TButton></article>
    </div>
  </section>
</template>
