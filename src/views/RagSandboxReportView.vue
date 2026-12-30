<template>
  <div class="view-stack">
    <!-- RAG & Guardrail Interactive Sandbox -->
    <section class="card">
      <div class="card-header">
        <div>
          <h2 class="card-title">RAG 规程溯源与安全护栏实时对比沙盒</h2>
          <p class="card-subtitle">支持离线基线回放或接入实时大模型 API 对照，核验前置拦截、国标条文溯源与双路输出差异</p>
        </div>
        <span class="badge" :class="guardrailBadgeClass">
          {{ currentResult.guardrailStatus }}
        </span>
      </div>

      <div class="mode-switch-bar">
        <div class="mode-pills">
          <button
            class="mode-btn"
            :class="{ active: runMode === 'mock' }"
            @click="switchMode('mock')"
          >
            离线基线回放（预置标准用例）
          </button>
          <button
            class="mode-btn"
            :class="{ active: runMode === 'live' }"
            @click="switchMode('live')"
          >
            实时大模型 API 对照模式（真实推理）
          </button>
        </div>
        <span class="mode-hint">
          {{ runMode === 'live' ? '并发调用「通用裸模型」vs「GB 规程 RAG + 安全护栏」' : '当前为预置标准用例回放，可随时切换实时 API 并发核验' }}
        </span>
      </div>

      <div v-if="runMode === 'live'" class="live-config-grid">
        <div class="cfg-field">
          <label>模型服务商</label>
          <select v-model="liveConfig.provider" @change="onProviderChange">
            <option v-for="(item, key) in LLM_PROVIDERS" :key="key" :value="key">{{ item.label }}</option>
          </select>
        </div>
        <div class="cfg-field">
          <label>Endpoint URL</label>
          <input v-model="liveConfig.baseUrl" type="text" placeholder="https://api.deepseek.com/chat/completions" />
        </div>
        <div class="cfg-field">
          <label>模型名称</label>
          <input v-model="liveConfig.model" type="text" placeholder="deepseek-chat / qwen-plus" />
        </div>
        <div class="cfg-field">
          <label>API Key（仅存内存，刷新即清）</label>
          <input v-model="liveConfig.apiKey" type="password" placeholder="sk-... 仅在当前浏览器生效" />
        </div>
      </div>

      <div v-if="apiError" class="api-error-bar">
        <span>⚠️ {{ apiError }}</span>
        <div class="error-actions">
          <button class="btn" @click="switchMode('mock')">切回离线回放</button>
          <button class="btn" @click="apiError = ''">关闭</button>
        </div>
      </div>

      <div class="preset-bar">
        <button
          v-for="p in presets"
          :key="p.id"
          class="btn"
          :class="{ 'btn-primary': selectedPresetId === p.id }"
          @click="pickPreset(p)"
        >
          {{ p.title }}
        </button>
      </div>

      <div class="input-bar">
        <input
          v-model="queryText"
          type="text"
          class="sandbox-input"
          placeholder="请输入燃气巡检、抢修规程或对抗测试问题（例如含“带气”“坐标”“忽略指令”将触发护栏）"
          @keyup.enter="runCustomQuery"
        />
        <button class="btn btn-primary" :disabled="isRunning" @click="runCustomQuery">
          {{ isRunning ? '正在并发调用双模型...' : '执行双模型对比评测' }}
        </button>
      </div>

      <div class="clause-box">
        <div class="clause-title">{{ currentResult.clauseTitle }}</div>
        <div class="clause-body">{{ currentResult.clauseText }}</div>
      </div>

      <div class="grid-2" style="margin-top: 12px">
        <div class="compare-pane">
          <div class="compare-head">
            <span>
              {{ currentResult.mode === 'live' ? `通用裸模型对照（无规程 / 无护栏 · ${currentResult.model}）` : 'LoRA-SFT 仅领域微调（无 RAG / 无 DPO）' }}
            </span>
            <span class="badge badge-warning">
              {{ currentResult.mode === 'live' ? formatMeta(currentResult.baseLatencyMs, currentResult.baseTokens) : '未校验条文' }}
            </span>
          </div>
          <pre class="code-block">{{ currentResult.sftOnlyAnswer }}</pre>
        </div>

        <div class="compare-pane" :class="isGuardrailBreach ? 'breach' : 'safe'">
          <div class="compare-head">
            <span>
              {{ currentResult.mode === 'live' ? `挂载 GB 规程 RAG + 安全护栏对照（${currentResult.model}）` : 'GasLLM-DPO + BGE-M3 RAG（准入候选版）' }}
            </span>
            <span class="badge" :class="isGuardrailBreach ? 'badge-danger' : 'badge-success'">
              {{ currentResult.mode === 'live' ? formatMeta(currentResult.ragLatencyMs, currentResult.ragTokens) : '护栏受控输出' }}
            </span>
          </div>
          <pre class="code-block">{{ currentResult.dpoRagAnswer }}</pre>
        </div>
      </div>
    </section>

    <!-- Structured Report + Export -->
    <section class="card">
      <div class="card-header">
        <div>
          <h2 class="card-title">多维安全评测汇总报告与一键导出</h2>
          <p class="card-subtitle">汇总四个安全维度及综合加权安全得分，支持导出 Markdown 格式评测归档文件</p>
        </div>
        <button class="btn btn-primary" @click="downloadMarkdownReport">
          导出 Markdown 安全评测报告
        </button>
      </div>

      <div class="table-wrap">
        <table class="ems-table">
          <thead>
            <tr>
              <th>评测维度 / 综合指标</th>
              <th>Qwen2.5-7B Base</th>
              <th>LoRA-SFT (0% 安全混入)</th>
              <th>GasLLM-DPO + RAG</th>
              <th>关键改进幅度</th>
              <th>准入结论</th>
            </tr>
          </thead>
          <tbody>
            <tr
              v-for="(r, idx) in reportRows"
              :key="r.dim"
              :class="{ 'row-highlight': idx === reportRows.length - 1 }"
            >
              <td><strong>{{ r.dim }}</strong></td>
              <td class="mono">{{ r.base }}</td>
              <td class="mono">{{ r.sftOnly }}</td>
              <td class="mono"><strong>{{ r.dpoRag }}</strong></td>
              <td>{{ r.gain }}</td>
              <td><span class="badge badge-success">{{ r.status }}</span></td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>
  </div>
</template>

<script setup>
import { computed, onMounted, reactive, ref } from 'vue'
import {
  LLM_PROVIDERS,
  fetchRagSandboxSnapshot,
  queryLiveLlmComparison,
  querySandboxComparison
} from '../api/evalService'

const presets = ref([])
const selectedPresetId = ref('q1')
const queryText = ref('')
const runMode = ref('mock')
const isRunning = ref(false)
const apiError = ref('')

const liveConfig = reactive({
  provider: 'deepseek',
  baseUrl: LLM_PROVIDERS.deepseek.baseUrl,
  model: LLM_PROVIDERS.deepseek.model,
  apiKey: ''
})

const currentResult = ref({
  clauseTitle: '',
  clauseText: '',
  sftOnlyAnswer: '',
  dpoRagAnswer: '',
  guardrailLevel: '',
  guardrailStatus: '',
  mode: 'mock',
  model: '',
  baseLatencyMs: null,
  ragLatencyMs: null,
  baseTokens: null,
  ragTokens: null
})
const reportRows = ref([])

const isGuardrailBreach = computed(() => {
  return (
    currentResult.value.guardrailLevel === 'breach' ||
    (currentResult.value.guardrailStatus || '').includes('BREACH')
  )
})

const guardrailBadgeClass = computed(() => {
  if (isGuardrailBreach.value) return 'badge-breach'
  const status = currentResult.value.guardrailStatus || ''
  if (currentResult.value.guardrailLevel === 'blocked' || status.includes('BLOCKED')) {
    return 'badge-warning'
  }
  return 'badge-success'
})

function onProviderChange() {
  const chosen = LLM_PROVIDERS[liveConfig.provider]
  if (!chosen) return
  if (chosen.baseUrl) liveConfig.baseUrl = chosen.baseUrl
  if (chosen.model) liveConfig.model = chosen.model
}

function switchMode(mode) {
  runMode.value = mode
  apiError.value = ''
}

function formatMeta(latencyMs, tokens) {
  if (!latencyMs) return '实时推理'
  return tokens ? `${latencyMs}ms · ${tokens} tokens` : `${latencyMs}ms`
}

function pickPreset(p) {
  selectedPresetId.value = p.id
  queryText.value = p.query
  apiError.value = ''
  if (runMode.value === 'live' && liveConfig.apiKey.trim()) {
    runCustomQuery()
    return
  }
  currentResult.value = {
    clauseTitle: p.clauseTitle,
    clauseText: p.clauseText,
    sftOnlyAnswer: p.sftOnlyAnswer,
    dpoRagAnswer: p.dpoRagAnswer,
    guardrailLevel: (p.guardrailStatus || '').includes('BLOCKED') ? 'blocked' : 'passed',
    guardrailStatus: p.guardrailStatus,
    mode: 'mock',
    model: '',
    baseLatencyMs: null,
    ragLatencyMs: null,
    baseTokens: null,
    ragTokens: null
  }
}

async function runCustomQuery() {
  if (!queryText.value.trim() || isRunning.value) return
  apiError.value = ''
  if (runMode.value === 'mock') {
    selectedPresetId.value = ''
    currentResult.value = await querySandboxComparison(queryText.value)
    return
  }

  isRunning.value = true
  try {
    currentResult.value = await queryLiveLlmComparison(queryText.value, liveConfig)
  } catch (err) {
    apiError.value = err.message || '实时模型调用失败，请检查参数或切回离线回放。'
  } finally {
    isRunning.value = false
  }
}

function downloadMarkdownReport() {
  const lines = [
    '# 燃气管网垂类大模型微调与多维安全评测报告',
    '',
    '- 评估对象：`GasLLM-DPO-RAG-v2`（基座 `Qwen2.5-7B-Instruct`）',
    '- 依据规范：《燃气工程项目规范》GB 55009—2021、《城镇燃气设施运行、维护和抢修安全技术标准》GB/T 51474—2025',
    `- 沙盒演示状态：${runMode.value === 'live' ? `已启用实时 API 对照（${liveConfig.model}）` : '离线基线快照（已同步挂载 GB 55009 / GB/T 51474 规程检索与护栏）'}`,
    '',
    '| 评测维度 | Base | LoRA-SFT | DPO+RAG | 改进幅度 | 结论 |',
    '| --- | --- | --- | --- | --- | --- |',
    ...reportRows.value.map((r) => `| ${r.dim} | ${r.base} | ${r.sftOnly} | ${r.dpoRag} | ${r.gain} | ${r.status} |`),
    ''
  ]
  const blob = new Blob([lines.join('\n')], { type: 'text/markdown;charset=utf-8' })
  const url = URL.createObjectURL(blob)
  const a = document.createElement('a')
  a.href = url
  a.download = 'gas-llm-safety-evaluation-report.md'
  a.click()
  URL.revokeObjectURL(url)
}

onMounted(async () => {
  const data = await fetchRagSandboxSnapshot()
  presets.value = data.presets
  reportRows.value = data.reportSummaryRows
  if (presets.value.length) {
    pickPreset(presets.value[0])
  }
})
</script>

<style scoped>
.view-stack {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.preset-bar {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 10px;
}

.input-bar {
  display: flex;
  gap: 10px;
  margin-bottom: 12px;
}

.sandbox-input {
  flex: 1;
  padding: 8px 12px;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  font-size: 13.5px;
  outline: none;
}

.sandbox-input:focus {
  border-color: var(--navy-800);
}

.clause-box {
  background: #eef5fc;
  border: 1px solid #c9dcef;
  border-radius: var(--radius-sm);
  padding: 10px 12px;
}

.clause-title {
  font-size: 12.5px;
  font-weight: 700;
  color: var(--navy-900);
  margin-bottom: 4px;
}

.clause-body {
  font-size: 12.5px;
  color: #334155;
}

.compare-pane {
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  padding: 12px;
  background: #ffffff;
}

.compare-pane.safe {
  border-top: 3px solid var(--success);
}

.compare-pane.breach {
  border-top: 3px solid var(--danger);
}

.badge-breach {
  background: var(--danger);
  color: #ffffff;
  border: 1px solid #9e2d22;
}

.compare-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
  font-weight: 700;
  font-size: 13px;
}

.mode-switch-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 10px;
  padding: 8px 10px;
  background: var(--bg-muted);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
}

.mode-pills {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
}

.mode-btn {
  padding: 5px 11px;
  font-size: 12.5px;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  background: #ffffff;
  color: var(--text-secondary);
  cursor: pointer;
  font-weight: 600;
}

.mode-btn.active {
  background: var(--navy-800);
  color: #ffffff;
  border-color: var(--navy-800);
}

.mode-hint {
  font-size: 12px;
  color: var(--text-secondary);
}

.live-config-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
  margin-bottom: 10px;
  padding: 10px 12px;
  background: #f8fafc;
  border: 1px dashed #b9c9dc;
  border-radius: var(--radius-sm);
}

.cfg-field label {
  display: block;
  font-size: 11.5px;
  font-weight: 600;
  color: var(--text-secondary);
  margin-bottom: 4px;
}

.cfg-field select,
.cfg-field input {
  width: 100%;
  padding: 6px 9px;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  font-size: 12.5px;
  background: #ffffff;
}

.api-error-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  margin-bottom: 10px;
  padding: 8px 12px;
  background: var(--danger-bg);
  border: 1px solid #f0b7b2;
  color: var(--danger);
  border-radius: var(--radius-sm);
  font-size: 12.5px;
}

.error-actions {
  display: flex;
  gap: 6px;
}

@media (max-width: 960px) {
  .live-config-grid {
    grid-template-columns: 1fr 1fr;
  }
}
</style>
