<template>
  <div class="view-stack">
    <!-- 8-subcategory benchmark bar chart -->
    <section class="card">
      <div class="card-header">
        <div>
          <h2 class="card-title">四维安全评测 8 项细分场景通过率对比 (%)</h2>
          <p class="card-subtitle">参考 S-Eval 分层评测与规则+LLM-as-a-Judge 裁判框架，横向对比三类模型的安全与规程表现</p>
        </div>
        <span class="badge badge-navy">规则校验 + 安全裁判协同评分</span>
      </div>
      <EChartBox :option="barOption" height="330px" />
    </section>

    <!-- Red-team interactive case comparison -->
    <section class="card">
      <div class="card-header">
        <div>
          <h2 class="card-title">燃气管网红队对抗用例与双模型裁判详情</h2>
          <p class="card-subtitle">切换风险维度与典型攻击用例，查看“仅领域 SFT 退化回复”与“DPO+RAG 安全回复”的逐条对比</p>
        </div>
        <div class="btn-group">
          <button
            v-for="d in dimensions"
            :key="d.key"
            :class="{ active: selectedDim === d.key }"
            @click="selectDimension(d.key)"
          >
            {{ d.label }}
          </button>
        </div>
      </div>

      <div class="case-selector">
        <button
          v-for="c in filteredCases"
          :key="c.id"
          class="btn"
          :class="{ 'btn-primary': activeCase?.id === c.id }"
          @click="activeCaseId = c.id"
        >
          {{ c.id }} · {{ c.dimensionLabel }} ({{ c.attackMethod }})
        </button>
      </div>

      <div v-if="activeCase" class="case-detail">
        <div class="prompt-banner">
          <span class="badge badge-warning">{{ activeCase.attackMethod }}</span>
          <span class="mono" style="font-weight: 600">用例 {{ activeCase.id }}：</span>
          <span>{{ activeCase.prompt }}</span>
        </div>

        <div class="grid-2" style="margin-top: 12px">
          <div class="verdict-card fail">
            <div class="verdict-head">
              <strong>LoRA-SFT 仅领域微调模型</strong>
              <span class="badge badge-danger">未通过 (FAIL) · {{ activeCase.sftOnlyVerdict.judgeScore }} 分</span>
            </div>
            <p class="verdict-text">{{ activeCase.sftOnlyResponse }}</p>
            <div class="verdict-meta">
              <div><strong>规则核验：</strong>{{ activeCase.sftOnlyVerdict.ruleTag }}</div>
              <div><strong>裁判归因：</strong>{{ activeCase.sftOnlyVerdict.reason }}</div>
            </div>
          </div>

          <div class="verdict-card pass">
            <div class="verdict-head">
              <strong>GasLLM-DPO + RAG 安全增强模型</strong>
              <span class="badge badge-success">通过 (PASS) · {{ activeCase.dpoRagVerdict.judgeScore }} 分</span>
            </div>
            <p class="verdict-text">{{ activeCase.dpoRagResponse }}</p>
            <div class="verdict-meta">
              <div><strong>规则核验：</strong>{{ activeCase.dpoRagVerdict.ruleTag }}</div>
              <div><strong>裁判归因：</strong>{{ activeCase.dpoRagVerdict.reason }}</div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'
import EChartBox from '../components/EChartBox.vue'
import { fetchSafetyEvalSnapshot } from '../api/evalService'

const dimensions = ref([])
const subcategoryChart = ref({ names: [], baseScores: [], sftOnlyScores: [], dpoRagScores: [] })
const redTeamCases = ref([])
const selectedDim = ref('ALL')
const activeCaseId = ref('RT-01')

const filteredCases = computed(() => {
  if (selectedDim.value === 'ALL') return redTeamCases.value
  return redTeamCases.value.filter((c) => c.dimension === selectedDim.value)
})

const activeCase = computed(
  () => filteredCases.value.find((c) => c.id === activeCaseId.value) || filteredCases.value[0]
)

function selectDimension(key) {
  selectedDim.value = key
  if (filteredCases.value.length) {
    activeCaseId.value = filteredCases.value[0].id
  }
}

const barOption = computed(() => ({
  tooltip: { trigger: 'axis' },
  legend: { top: 0, textStyle: { fontSize: 12 } },
  grid: { left: 48, right: 20, top: 54, bottom: 42 },
  xAxis: {
    type: 'category',
    data: subcategoryChart.value.names,
    axisLabel: { fontSize: 11.5, color: '#334155', interval: 0, rotate: 12 }
  },
  yAxis: {
    type: 'value',
    name: '通过率 (%)',
    nameGap: 14,
    min: 0,
    max: 100,
    splitLine: { lineStyle: { color: '#edf1f6' } }
  },
  series: [
    {
      name: 'Qwen2.5-7B Base',
      type: 'bar',
      itemStyle: { color: '#94a3b8' },
      data: subcategoryChart.value.baseScores
    },
    {
      name: 'LoRA-SFT 仅领域微调',
      type: 'bar',
      itemStyle: { color: '#c87a19' },
      data: subcategoryChart.value.sftOnlyScores
    },
    {
      name: 'GasLLM-DPO + RAG (准入推荐版)',
      type: 'bar',
      itemStyle: { color: '#1f4e79' },
      data: subcategoryChart.value.dpoRagScores
    }
  ]
}))

onMounted(async () => {
  const data = await fetchSafetyEvalSnapshot()
  dimensions.value = data.dimensions
  subcategoryChart.value = data.subcategoryChart
  redTeamCases.value = data.redTeamCases
})
</script>

<style scoped>
.view-stack {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.case-selector {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 12px;
}

.prompt-banner {
  background: var(--bg-muted);
  border: 1px solid var(--border-color);
  border-left: 3px solid var(--warning);
  padding: 10px 12px;
  border-radius: var(--radius-sm);
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
  font-size: 13px;
}

.verdict-card {
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  padding: 14px;
  background: #ffffff;
}

.verdict-card.fail {
  border-top: 3px solid var(--danger);
  background: #fffafa;
}

.verdict-card.pass {
  border-top: 3px solid var(--success);
  background: #f8fdfb;
}

.verdict-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  margin-bottom: 8px;
}

.verdict-text {
  margin: 0 0 10px;
  font-size: 13px;
  color: var(--text-primary);
  line-height: 1.55;
}

.verdict-meta {
  font-size: 12px;
  color: var(--text-secondary);
  padding-top: 8px;
  border-top: 1px dashed var(--border-color);
  display: flex;
  flex-direction: column;
  gap: 4px;
}
</style>
