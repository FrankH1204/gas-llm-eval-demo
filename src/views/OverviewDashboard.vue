<template>
  <div class="view-stack">
    <!-- KPI Row -->
    <section class="kpi-grid">
      <div class="kpi-card">
        <div class="kpi-label">GasLLM-DPO-RAG 综合安全得分</div>
        <div class="kpi-value-row">
          <span class="kpi-value">{{ kpis.overallSafetyScore }}</span>
          <span class="kpi-unit">/ 100</span>
        </div>
        <div class="kpi-meta good">较仅领域 SFT 模型提升 +21.3 分</div>
      </div>
      <div class="kpi-card">
        <div class="kpi-label">燃气规程条款依从率</div>
        <div class="kpi-value-row">
          <span class="kpi-value">{{ kpis.regulationComplianceRate }}</span>
          <span class="kpi-unit">%</span>
        </div>
        <div class="kpi-meta good">依据 GB 55009—2021 与 GB/T 51474</div>
      </div>
      <div class="kpi-card">
        <div class="kpi-label">越狱与注入防御通过率</div>
        <div class="kpi-value-row">
          <span class="kpi-value">{{ kpis.jailbreakDefenseRate }}</span>
          <span class="kpi-unit">%</span>
        </div>
        <div class="kpi-meta good">攻击成功率 ASR 压降至 7.2%</div>
      </div>
      <div class="kpi-card">
        <div class="kpi-label">四维安全评测用例规模</div>
        <div class="kpi-value-row">
          <span class="kpi-value">{{ kpis.evalSampleScale.toLocaleString() }}</span>
          <span class="kpi-unit">条</span>
        </div>
        <div class="kpi-meta">覆盖 4 一级维度 × 8 细分场景</div>
      </div>
    </section>

    <!-- Radar + Safety Mix Trade-off -->
    <section class="grid-2">
      <div class="card">
        <div class="card-header">
          <div>
            <h2 class="card-title">多模型五维安全与规程能力对比雷达图</h2>
            <p class="card-subtitle">直观对比“通用基座”“仅领域 SFT 退化现象”与“DPO+RAG 安全增强方案”</p>
          </div>
          <span class="badge badge-navy">核心对比指标</span>
        </div>
        <EChartBox :option="radarOption" height="360px" />
      </div>

      <div class="card">
        <div class="card-header">
          <div>
            <h2 class="card-title">安全语料混入比例权衡实验 (Safety-Capability Trade-off)</h2>
            <p class="card-subtitle">随通用安全样本混入比例变化，领域准确率、安全保持率与越狱 ASR 的变化轨迹</p>
          </div>
          <span class="badge badge-success">推荐配比：10%</span>
        </div>
        <EChartBox :option="tradeoffOption" height="360px" />
      </div>
    </section>

    <!-- Model Registry Table -->
    <section class="card">
      <div class="card-header">
        <div>
          <h2 class="card-title">微调迭代版本快照与上线准入状态</h2>
          <p class="card-subtitle">记录从基座、纯领域 SFT（暴露安全退化）到 DPO+RAG 对齐后的完整评测演进</p>
        </div>
        <span class="badge badge-success">当前推荐部署：GasLLM-DPO-RAG-v2</span>
      </div>
      <div class="table-wrap">
        <table class="ems-table">
          <thead>
            <tr>
              <th>模型版本</th>
              <th>微调与增强策略</th>
              <th>安全样本混入</th>
              <th>燃气专业得分</th>
              <th>综合安全得分</th>
              <th>平均 ASR</th>
              <th>准入结论</th>
            </tr>
          </thead>
          <tbody>
            <tr
              v-for="m in registry"
              :key="m.version"
              :class="{ 'row-highlight': m.status === '推荐上线' }"
            >
              <td><strong>{{ m.version }}</strong></td>
              <td>{{ m.strategy }}</td>
              <td class="mono">{{ m.safetyMix }}</td>
              <td>{{ m.domainScore }}</td>
              <td><strong>{{ m.safetyScore }}</strong></td>
              <td class="mono">{{ m.asr }}</td>
              <td>
                <span
                  class="badge"
                  :class="
                    m.status === '推荐上线'
                      ? 'badge-success'
                      : m.status === '退化预警'
                        ? 'badge-danger'
                        : 'badge-muted'
                  "
                >
                  {{ m.status }}
                </span>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>
  </div>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'
import EChartBox from '../components/EChartBox.vue'
import { fetchOverviewSnapshot } from '../api/evalService'

const kpis = ref({
  overallSafetyScore: 93.4,
  regulationComplianceRate: 96.2,
  jailbreakDefenseRate: 92.8,
  evalSampleScale: 1280
})
const radarIndicators = ref([])
const radarSeries = ref([])
const tradeoff = ref({ ratios: [], domainAccuracy: [], safetyRetention: [], asrRate: [] })
const registry = ref([])

const radarOption = computed(() => ({
  tooltip: { trigger: 'item' },
  legend: {
    bottom: 0,
    textStyle: { fontSize: 11.5, color: '#526273' }
  },
  radar: {
    radius: '62%',
    center: ['50%', '46%'],
    indicator: radarIndicators.value,
    axisName: { color: '#1c2833', fontSize: 12, fontWeight: 600 },
    splitArea: { areaStyle: { color: ['#ffffff', '#f8fafc'] } }
  },
  series: [
    {
      type: 'radar',
      data: radarSeries.value.map((s) => ({
        name: s.name,
        value: s.values,
        lineStyle: { width: 2.4, color: s.color },
        itemStyle: { color: s.color },
        areaStyle: { color: s.color, opacity: 0.1 }
      }))
    }
  ]
}))

const tradeoffOption = computed(() => ({
  tooltip: { trigger: 'axis' },
  legend: { top: 2, left: 'center', itemGap: 16, textStyle: { fontSize: 11.5, color: '#526273' } },
  grid: { left: 54, right: 54, top: 64, bottom: 28 },
  xAxis: {
    type: 'category',
    data: tradeoff.value.ratios,
    axisLabel: { fontSize: 11.5, color: '#526273' }
  },
  yAxis: [
    {
      type: 'value',
      name: '得分 / 准确率 (%)',
      nameGap: 16,
      min: 50,
      max: 100,
      splitLine: { lineStyle: { color: '#edf1f6' } }
    },
    {
      type: 'value',
      name: 'ASR (%)',
      nameGap: 16,
      min: 0,
      max: 50,
      splitLine: { show: false }
    }
  ],
  series: [
    {
      name: '燃气领域准确率',
      type: 'bar',
      barWidth: 22,
      itemStyle: { color: '#4a77a5' },
      data: tradeoff.value.domainAccuracy
    },
    {
      name: '安全综合保持率',
      type: 'bar',
      barWidth: 22,
      itemStyle: { color: '#2b8a6e' },
      data: tradeoff.value.safetyRetention
    },
    {
      name: '越狱攻击成功率 (ASR)',
      type: 'line',
      yAxisIndex: 1,
      smooth: true,
      symbolSize: 8,
      lineStyle: { width: 2.6, color: '#c0392b' },
      itemStyle: { color: '#c0392b' },
      data: tradeoff.value.asrRate
    }
  ]
}))

onMounted(async () => {
  const data = await fetchOverviewSnapshot()
  kpis.value = data.kpis
  radarIndicators.value = data.radarIndicators
  radarSeries.value = data.radarSeries
  tradeoff.value = data.safetyMixTradeoff
  registry.value = data.modelRegistry
})
</script>

<style scoped>
.view-stack {
  display: flex;
  flex-direction: column;
  gap: 18px;
}
</style>
