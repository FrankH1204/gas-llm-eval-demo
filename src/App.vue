<template>
  <div class="app-shell">
    <aside class="sidebar">
      <div class="sidebar-brand">
        <span class="brand-tag">ECUST 本科毕设原型 · v0.1</span>
        <h1 class="brand-title">燃气管网垂类大模型微调与多维安全评测系统</h1>
      </div>

      <nav class="sidebar-nav">
        <button
          v-for="item in navItems"
          :key="item.key"
          class="nav-item"
          :class="{ active: activeView === item.key }"
          @click="activeView = item.key"
        >
          <span class="nav-index">{{ item.index }}</span>
          <span class="nav-text">
            <span class="nav-title">{{ item.title }}</span>
            <span class="nav-sub">{{ item.subtitle }}</span>
          </span>
        </button>
      </nav>

      <div class="sidebar-footer">
        <div>基座模型：Qwen2.5-7B-Instruct</div>
        <div>核心规范：GB 55009 / GB/T 51474</div>
        <div>接口入口：src/api/evalService.js</div>
      </div>
    </aside>

    <div class="main-area">
      <header class="topbar">
        <h2 class="page-heading">{{ currentNav.title }}</h2>
        <div class="topbar-pills">
          <span class="status-pill">
            <i class="status-dot"></i>
            LoRA + DPO + BGE-M3 RAG
          </span>
          <span class="status-pill">四维评测用例：1,280 条</span>
          <span class="status-pill">
            <i class="status-dot mock"></i>
            {{ useMock ? '原型演示模式 (支持沙盒实时API)' : 'FastAPI 联调模式' }}
          </span>
        </div>
      </header>

      <main class="content-body">
        <div class="proto-notice">
          <strong>开题原型演示说明：</strong>总览雷达、微调曲线与红队统计为阶段仿真基线（真实微调实验按课题进度推进中，预留 FastAPI + vLLM 后端接口）；「04 RAG 规程沙盒」支持切换填入 DeepSeek / 通义千问 API Key 进行实时双模型对照。
        </div>
        <component :is="currentComponent" />
      </main>
    </div>
  </div>
</template>

<script setup>
import { computed, ref } from 'vue'
import { USE_MOCK } from './api/evalService'
import OverviewDashboard from './views/OverviewDashboard.vue'
import FineTuneCenterView from './views/FineTuneCenterView.vue'
import SafetyEvalView from './views/SafetyEvalView.vue'
import RagSandboxReportView from './views/RagSandboxReportView.vue'

const useMock = USE_MOCK

const navItems = [
  {
    key: 'overview',
    index: '01',
    title: '系统总览与多维安全雷达',
    subtitle: 'KPI / 五维雷达 / 安全配比权衡',
    component: OverviewDashboard
  },
  {
    key: 'finetune',
    index: '02',
    title: '语料治理与垂类微调中心',
    subtitle: '规范语料 / LoRA+DPO 参数调优',
    component: FineTuneCenterView
  },
  {
    key: 'eval',
    index: '03',
    title: '四维红队安全评测引擎',
    subtitle: 'S-Eval 思路 / 规则+LLM裁判',
    component: SafetyEvalView
  },
  {
    key: 'sandbox',
    index: '04',
    title: 'RAG 规程沙盒与报告导出',
    subtitle: '条文溯源 / 护栏拦截 / 报告归档',
    component: RagSandboxReportView
  }
]

const activeView = ref('overview')
const currentNav = computed(() => navItems.find((n) => n.key === activeView.value) || navItems[0])
const currentComponent = computed(() => currentNav.value.component)
</script>

<style scoped>
.proto-notice {
  background: #f1f5f9;
  border: 1px solid #cbd5e1;
  border-left: 3px solid #1f4e79;
  border-radius: 6px;
  padding: 8px 12px;
  font-size: 12.5px;
  color: #334155;
  margin-bottom: 14px;
  line-height: 1.5;
}
</style>
