<template lang="pug">
  g#stop-location
    g(v-for="stop in stopLocations" :key="stop.id")
      circle(
        :cx="lontrans(stop.coord.lon)"
        :cy="lattrans(stop.coord.lat)"
        r="2"
      )
      text(
        text-anchor="middle"
        :x="lontrans(stop.coord.lon)"
        :y="lattrans(stop.coord.lat) - 12"
      )
        | {{ stop.name }}
</template>

<script lang="ts">
import { defineComponent, onMounted, PropType, ref, toRefs } from '@nuxtjs/composition-api'

import { BusStopGroup } from '@/util/busDataType'

import { getData, DataType } from '../util'

export default defineComponent({
  props: {
    lontrans: { type: Function as PropType<d3.ScaleLinear<number, number, never>>, required: true },
    lattrans: { type: Function as PropType<d3.ScaleLinear<number, number, never>>, required: true },
  },
  setup(props) {
    const { lontrans, lattrans } = toRefs(props)

    const getLon = (i: number) => lontrans.value(i * 0.01 + 121.28)
    const getLat = (i: number) => lattrans.value(i * 0.01 +  24.67)

    const stopLocations = ref<Array<any>>([])

    onMounted(async() => {
    })

    return { stopLocations }
  },
})
</script>

<style lang="sass" scoped>
#stop-location
  circle
    fill: #FFFFFF
    transition: 100ms
    stroke: #000000
    stroke-width: .5px

  text
    fill: #FFFFFF
    font-size: 8px
    background-color: rgba(255,255,255,.5)
    font-weight: 200
    opacity: 0
    stroke: #000000
    stroke-width: .3px
    transition: 100ms

  &>g:hover
    &>circle
      r: 4
    &>text
      opacity: 1
      font-size: 12px
      font-weight: 800

</style>
