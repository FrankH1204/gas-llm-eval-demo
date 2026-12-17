<template>
  <div ref="chartEl" class="echart-container" :style="{ height }"></div>
</template>

<script setup>
import { onMounted, onBeforeUnmount, ref, watch } from 'vue'
import * as echarts from 'echarts'

const props = defineProps({
  option: {
    type: Object,
    required: true
  },
  height: {
    type: String,
    default: '340px'
  }
})

const emit = defineEmits(['chart-click'])
const chartEl = ref(null)
let chartInstance = null
let resizeObserver = null

function renderChart() {
  if (!chartInstance || !props.option) return
  chartInstance.setOption(props.option, { notMerge: true })
}

onMounted(() => {
  if (!chartEl.value) return
  chartInstance = echarts.init(chartEl.value)
  renderChart()

  chartInstance.on('click', (params) => {
    emit('chart-click', params)
  })

  resizeObserver = new ResizeObserver(() => {
    if (chartInstance) {
      chartInstance.resize()
    }
  })
  resizeObserver.observe(chartEl.value)
})

watch(
  () => props.option,
  () => {
    renderChart()
  },
  { deep: true }
)

onBeforeUnmount(() => {
  if (resizeObserver) {
    resizeObserver.disconnect()
    resizeObserver = null
  }
  if (chartInstance) {
    chartInstance.dispose()
    chartInstance = null
  }
})
</script>

<style scoped>
.echart-container {
  width: 100%;
}
</style>
