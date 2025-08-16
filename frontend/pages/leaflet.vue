<template lang="pug">
  #map
    l-map(:zoom="zoom" :center="center")
      l-tile-layer(url="https://tiles.stadiamaps.com/tiles/alidade_smooth_dark/{z}/{x}/{y}{r}.png")
      l-polyline(
        v-for="(p, i) in routePath"
        :key="`${p.id}-${i}`"
        :id="`route-path-${p.id}-${i}`"
        :lat-lngs="p.coord"
        color="#FF3344"
      )
      l-polyline(
        v-for="(sec, i) in sections"
        :key="sec.id"
        :id="`route-${sec.from}-${sec.to}`"
        :lat-lngs="sec.coord"
        color="#88DDDD"
      )
      l-circle-marker(
        v-for="stop in stopLocations"
        :key="stop.id"
        :lat-lng="stop.coord"
        :radius="3"
        color="#000000"
        fillColor="#FFFFFF"
        :fillOpacity="1"
        :weight="1"
      )
</template>

<script lang="ts">
import { defineComponent, onMounted, ref } from '@nuxtjs/composition-api'

import { getData, DataType } from '@/util'
import { BusStopGroup, Section } from '@/util/busDataType'

export default defineComponent({
  setup() {
    const zoom = 13
    const center = [25.04625513152751, 121.51753232539197]

    const routePath = ref<Array<any>>([])
    const sections = ref<Array<Section & { coord: Array<Array<number>> }>>([])
    const groups = ref<Array<BusStopGroup>>([])
    const stopLocations = ref<Array<any>>([])

    onMounted(async() => {
      const data = (await getData(DataType.RoutePath)) as any
      routePath.value = data.features.map((p: any) => {
        return {
          id: p.properties.BAD_CHINES,
          coord: p.geometry.coordinates.map(
            ([lon, lat]: Array<number>) => [lat, lon],
          ),
        }
      })

      sections.value = (await getData<Section>(DataType.Section))
        .slice(0, 1000)
        .map(x => ({ ... x, coord: [] }))
      groups.value = await getData<BusStopGroup>(DataType.StopGroup)
      sections.value.forEach(sec => {
        const fromGroup = groups.value.find(g => g.id === sec.from)
        const toGroup = groups.value.find(g => g.id === sec.to)
        if (!fromGroup || !toGroup) return
        sec.coord = [
          [fromGroup.coord.lat, fromGroup.coord.lon],
          [toGroup.coord.lat, toGroup.coord.lon],
        ]
      })

      const data2 = await getData<BusStopGroup>(DataType.StopGroup)
      data2.map(d => ({
        ...d,
        coord: [d.coord.lat, d.coord.lon]
      }))
      stopLocations.value = data2

    })

    return {
      zoom,
      center,
      routePath,
      sections,
      stopLocations,
    }
  },
})
</script>

<style lang="sass" scoped>
#map
  height: 100vh
  background-color: black
</style>
