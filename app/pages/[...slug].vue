<script setup lang="ts">
const route = useRoute()

const { data: page } = await useAsyncData('page-' + route.path, () => {
  return queryCollection('content').path(route.path).first()
})

const { data, refresh } = await useAsyncData(() => new Promise((resolve) => resolve(Date.now())))

const dataProp = computed(() => { 
  return {
    test: data.value
  }
})

onMounted(() => {
  setInterval(() => {
    refresh()
  }, 1000);
})
</script>

<template>
  <ContentRenderer
    v-if="page"
    :value="page"
    :data="dataProp"
  />
</template>
