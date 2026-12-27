<script setup lang="ts">
// Os três posts mais novos do blog; sem post no ar, a seção não aparece.
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
const { editing } = useRhSite()
const blog = useRhBlogInfo()
// Site sem blog: nem consulta.
const data = blog.enabled ? (await useRhBlogPosts()).data : null
const posts = computed(() => (data?.value?.items ?? []).slice(0, 3))
</script>

<template>
  <section v-if="posts.length || editing" class="a-w a-sec a-posts">
    <SecHead :p="p" />
    <p v-if="!posts.length" class="a-muted a-mid">Os posts do blog aparecem aqui.</p>
    <div class="a-g3">
      <NuxtLink v-for="x in posts" :key="x.slug" :to="`${blog.path}/${x.slug}`" class="a-post">
        <RhImage v-if="x.cover?.landscape" :image="x.cover.landscape" format="LANDSCAPE" sizes="(min-width: 940px) 33vw, 100vw" />
        <h3>{{ x.title }}</h3><p v-if="x.excerpt">{{ x.excerpt }}</p>
      </NuxtLink>
    </div>
    <p v-if="posts.length" class="a-mid"><NuxtLink :to="blog.path" class="a-btn a-btn--line">Ver o blog</NuxtLink></p>
  </section>
</template>
