<template lang="pug">
  g#sections
    path(
      v-for="(sec, i) in sections"
      :key="sec.id"
      :id="`route-${sec.from}-${sec.to}`"
      :d="sec.line"
    )
</template>

<script lang="ts">

import { defineComponent, onMounted, PropType, ref, toRefs } from '@nuxtjs/composition-api'

import * as d3 from 'd3'

import { getData, DataType } from '../util'
import { BusStopGroup, Section } from '../util/busDataType'

export default defineComponent({
  props: {
    lontrans: { type: Function as PropType<d3.ScaleLinear<number, number, never>>, required: true },
    lattrans: { type: Function as PropType<d3.ScaleLinear<number, number, never>>, required: true },
  },
  setup(props) {
    const { lontrans, lattrans } = toRefs(props)

    const getLon = (i: number) => lontrans.value(i * 0.01 + 121.28)
    const getLat = (i: number) => lattrans.value(i * 0.01 +  24.67)

    const sections = ref<Array<Section & { line: string }>>([])
    const groups = ref<Array<BusStopGroup>>([])

    onMounted(async() => {
      sections.value = (await getData<Section>(DataType.Section))
        .map(x => ({ ... x, line: '' }))
      groups.value = await getData<BusStopGroup>(DataType.StopGroup)
      sections.value.forEach(sec => {
        const fromGroup = groups.value.find(g => g.id === sec.from)
        const toGroup = groups.value.find(g => g.id === sec.to)
        if (!fromGroup || !toGroup) return
        const line = d3.line()([
          [lontrans.value(fromGroup.coord.lon), lattrans.value(fromGroup.coord.lat)],
          [lontrans.value(toGroup.coord.lon), lattrans.value(toGroup.coord.lat)],
        ])
        sec.line = line || ''
      })
    })

    return { sections }
  },
})
</script>

<style lang="sass" scoped>
#sections
  path
    fill: none
    stroke: #88DDDD
    stroke-width: 1px

</style>
