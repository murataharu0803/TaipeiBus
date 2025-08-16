<template lang="pug">
  g#route-path
    g(
      v-for="(p, i) in routePath"
      :key="p.id"
      :id="`route-path-${p.id}`"
    )
      path(:d="p.line")
</template>

<script lang="ts">
import { defineComponent, onMounted, PropType, ref, toRefs } from '@nuxtjs/composition-api'

import * as d3 from 'd3'

import { DataType, getData } from '@/util'

export default defineComponent({
  props: {
    lontrans: { type: Function as PropType<d3.ScaleLinear<number, number, never>>, required: true },
    lattrans: { type: Function as PropType<d3.ScaleLinear<number, number, never>>, required: true },
  },
  setup(props) {
    const { lontrans, lattrans } = toRefs(props)

    const getLon = (i: number) => lontrans.value(i * 0.01 + 121.28)
    const getLat = (i: number) => lattrans.value(i * 0.01 +  24.67)

    const routePath = ref<Array<any>>([])

    onMounted(async() => {
      const data = (await getData(DataType.RoutePath)) as any
      routePath.value = data.features.map((p: any) => {
        const coords = p.geometry.coordinates
        const line = d3.line()(coords.map(([lon, lat]: [number, number]) => [
          lontrans.value(lon),
          lattrans.value(lat),
        ]))
        return { id: p.properties.BAD_CHINES, line }
      })
    })

    return { getLon, getLat, routePath }
  },
})
</script>

<style lang="sass" scoped>
#route-path
  path
    fill: none
    stroke: #FF3344
    stroke-width: 1px

</style>
