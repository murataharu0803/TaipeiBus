<template lang="pug">
  div#main(:style="{ width: `${mapwd}px`, height: `${mapht}px` }")
    svg(:width="mapwd" :height="mapht")
      TaipeiMap(:style="{ transform: `scale(${scale})` }")
      Grid(:lontrans="lontrans" :lattrans="lattrans" :width="mapwd" :height="mapht")
      RoutePath(:lontrans="lontrans" :lattrans="lattrans")
      Section(:lontrans="lontrans" :lattrans="lattrans")
      StopLocation(:lontrans="lontrans" :lattrans="lattrans")
</template>

<script lang="ts">
import { defineComponent, PropType, toRefs } from '@nuxtjs/composition-api'

import * as d3 from 'd3'

export default defineComponent({
  setup(props) {
    const scale = 20
    const mapwd = 800 * scale
    const mapht = 692 * scale
    const lontrans = d3.scaleLinear().range([0, mapwd]).domain([121.281765, 122.008083])
    const lattrans = d3.scaleLinear().range([mapht, 0]).domain([ 24.672875,  25.30056 ])

    return {
      scale,
      mapwd,
      mapht,
      lontrans,
      lattrans,
    }
  },
})
</script>

<style lang="sass" scoped>
#main
  height: 100vh
  background-color: black
</style>
