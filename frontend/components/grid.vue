<template lang="pug">
  g#gridlines
    g#gridlines-lon
      path(
        v-for="i in 72"
        :key="i"
        :d="`M ${getLon(i)} 0 L ${getLon(i)} ${height}`"
      )
    g#gridlines-lat
      path(
        v-for="i in 63"
        :key="i"
        :d="`M 0 ${getLat(i)} L ${width} ${getLat(i)}`"
      )
</template>

<script lang="ts">
import { defineComponent, PropType, toRefs } from '@nuxtjs/composition-api'

export default defineComponent({
  props: {
    width: { type: Number, required: true },
    height: { type: Number, required: true },
    lontrans: { type: Function as PropType<d3.ScaleLinear<number, number, never>>, required: true },
    lattrans: { type: Function as PropType<d3.ScaleLinear<number, number, never>>, required: true },
  },
  setup(props) {
    const { lontrans, lattrans } = toRefs(props)

    const getLon = (i: number) => lontrans.value(i * 0.01 + 121.28)
    const getLat = (i: number) => lattrans.value(i * 0.01 +  24.67)

    return { getLon, getLat }
  },
})
</script>

<style lang="sass" scoped>
#gridlines
  fill: none
  stroke: #888888
  stroke-width: .5px
</style>
