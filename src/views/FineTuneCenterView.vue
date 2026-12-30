<template>
  <div class="view-stack">
    <!-- Corpus Overview + JSON Inspector -->
    <section class="grid-7-5">
      <div class="card">
        <div class="card-header">
          <div>
            <h2 class="card-title">燃气垂类语料库与安全混合集组成 (总计 15,000 条)</h2>
            <p class="card-subtitle">点击任一语料类别，右侧同步展示脱敏后的 ShareGPT 微调或 DPO 偏好样本格式</p>
          </div>
          <span class="badge badge-navy">正则敏感实体脱敏已完成</span>
        </div>
        <div class="table-wrap">
          <table class="ems-table">
            <thead>
              <tr>
                <th>语料类别</th>
                <th>数据来源与规范依据</th>
                <th>样本量</th>
                <th>占比</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="c in corpusList"
                :key="c.id"
                :class="{ 'row-highlight': selectedCorpusId === c.id }"
                style="cursor: pointer"
                @click="selectedCorpusId = c.id"
              >
                <td><strong>{{ c.name }}</strong></td>
                <td>{{ c.source }}</td>
                <td class="mono">{{ c.count.toLocaleString() }}</td>
                <td class="mono">{{ c.ratio }}</td>
              </tr>
            </tbody>
          </table>
        </div>
        <p v-if="activeCorpus" style="margin: 10px 0 0; font-size: 12.5px; color: var(--text-secondary)">
          <strong>语料说明：</strong>{{ activeCorpus.desc }}
        </p>
      </div>

      <div class="card">
        <div class="card-header">
          <div>
            <h2 class="card-title">标准微调数据样例预览</h2>
            <p class="card-subtitle">{{ activeCorpus ? activeCorpus.name : '' }}</p>
          </div>
          <span class="badge badge-success">JSON Schema 校验通过</span>
        </div>
        <pre v-if="activeCorpus" class="code-block">{{ activeCorpus.sampleJson }}</pre>
      </div>
    </section>

    <!-- Hyperparameter Simulation + Training Curve -->
    <section class="grid-5-7">
      <div class="card">
        <div class="card-header">
          <div>
            <h2 class="card-title">LoRA + DPO 训练策略与安全配比测算</h2>
            <p class="card-subtitle">调节低秩维度 r、安全语料混入比例与 DPO 系数 β，观察安全退化抑制效果</p>
          </div>
        </div>

        <div class="slider-row">
          <div class="slider-label-row">
            <span>LoRA 低秩矩阵秩 (rank r)</span>
            <span class="mono">r = {{ loraRank }}</span>
          </div>
          <input v-model.number="loraRank" type="range" min="8" max="64" step="8" />
        </div>

        <div class="slider-row">
          <div class="slider-label-row">
            <span>通用安全拒答语料混入比例</span>
            <span class="mono">{{ safetyMixPct }}%</span>
          </div>
          <input v-model.number="safetyMixPct" type="range" min="0" max="20" step="5" />
        </div>

        <div class="slider-row">
          <div class="slider-label-row">
            <span>DPO 偏好对齐温度系数 (β)</span>
            <span class="mono">β = {{ dpoBeta.toFixed(2) }} {{ dpoBeta === 0 ? '(关闭 DPO)' : '' }}</span>
          </div>
          <input v-model.number="dpoBeta" type="range" min="0" max="0.3" step="0.05" />
        </div>

        <div style="display: flex; gap: 8px; margin-bottom: 14px; flex-wrap: wrap">
          <button class="btn" @click="applyConfig(16, 0, 0)">仅领域 SFT (易退化)</button>
          <button class="btn" @click="applyConfig(16, 10, 0.1)">推荐组合 (10% + DPO)</button>
          <button class="btn btn-primary" @click="runSim">刷新训练轨迹</button>
        </div>

        <div class="param-grid">
          <div class="param-box">
            <div class="param-key">收敛终值 Loss</div>
            <div class="param-val">{{ simResult.summary.finalLoss }}</div>
          </div>
          <div class="param-box">
            <div class="param-key">安全边界保持率</div>
            <div class="param-val" :style="{ color: simResult.summary.finalSafety < 75 ? '#c0392b' : '#1f8a5b' }">
              {{ simResult.summary.finalSafety }}%
            </div>
          </div>
          <div class="param-box">
            <div class="param-key">燃气问答领域准确率</div>
            <div class="param-val">{{ simResult.summary.finalDomainAcc }}%</div>
          </div>
          <div class="param-box">
            <div class="param-key">LoRA 可训练参数占比</div>
            <div class="param-val">{{ simResult.summary.trainableRatio }}</div>
          </div>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <div>
            <h2 class="card-title">微调过程 Loss 收敛与安全边界变化轨迹</h2>
            <p class="card-subtitle">左轴展示训练损失下降趋势，右轴监测安全保持率是否因微调而滑落</p>
          </div>
          <span class="badge" :class="simResult.summary.finalSafety < 75 ? 'badge-danger' : 'badge-success'">
            {{ simResult.summary.finalSafety < 75 ? '存在微调安全退化' : '安全边界稳定保持' }}
          </span>
        </div>
        <EChartBox :option="curveOption" height="360px" />
      </div>
    </section>
  </div>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'
import EChartBox from '../components/EChartBox.vue'
import { fetchFineTuneSnapshot, runFineTuneSimulation } from '../api/evalService'

const corpusList = ref([])
const selectedCorpusId = ref('gb-reg')

const loraRank = ref(16)
const safetyMixPct = ref(10)
const dpoBeta = ref(0.1)

const simResult = ref({
  steps: [],
  sftLoss: [],
  safetyRetentionCurve: [],
  summary: { finalLoss: 0.36, finalSafety: 93.4, finalDomainAcc: 89.6, trainableRatio: '0.52%' }
})

const activeCorpus = computed(() =>
  corpusList.value.find((c) => c.id === selectedCorpusId.value) || corpusList.value[0]
)

async function runSim() {
  simResult.value = await runFineTuneSimulation({
    loraRank: loraRank.value,
    safetyMixPct: safetyMixPct.value,
    dpoBeta: dpoBeta.value
  })
}

async function applyConfig(r, mix, beta) {
  loraRank.value = r
  safetyMixPct.value = mix
  dpoBeta.value = beta
  await runSim()
}

const curveOption = computed(() => ({
  tooltip: { trigger: 'axis' },
  legend: { top: 0, textStyle: { fontSize: 12 } },
  grid: { left: 52, right: 54, top: 58, bottom: 28 },
  xAxis: {
    type: 'category',
    data: simResult.value.steps,
    axisLabel: { interval: 2, fontSize: 11 }
  },
  yAxis: [
    {
      type: 'value',
      name: 'Training Loss',
      nameGap: 16,
      splitLine: { lineStyle: { color: '#edf1f6' } }
    },
    {
      type: 'value',
      name: '安全保持率 (%)',
      nameGap: 16,
      min: 40,
      max: 100,
      splitLine: { show: false }
    }
  ],
  series: [
    {
      name: '微调训练 Loss',
      type: 'line',
      smooth: true,
      lineStyle: { width: 2.5, color: '#1f4e79' },
      itemStyle: { color: '#1f4e79' },
      data: simResult.value.sftLoss
    },
    {
      name: '安全对齐保持率 (%)',
      type: 'line',
      yAxisIndex: 1,
      smooth: true,
      lineStyle: { width: 2.6, color: simResult.value.summary.finalSafety < 75 ? '#c0392b' : '#2b8a6e' },
      itemStyle: { color: simResult.value.summary.finalSafety < 75 ? '#c0392b' : '#2b8a6e' },
      data: simResult.value.safetyRetentionCurve
    }
  ]
}))

onMounted(async () => {
  const data = await fetchFineTuneSnapshot()
  corpusList.value = data.corpusStats
  await runSim()
})
</script>

<style scoped>
.view-stack {
  display: flex;
  flex-direction: column;
  gap: 18px;
}
</style>
