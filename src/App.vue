<template>
  <div class="app-shell">
    <aside class="sidebar">
      <div class="sidebar-brand">
        <span class="brand-tag">GasGuard Enterprise · v2.4</span>
        <h1 class="brand-title">燃气管网大模型<br />安全准入评测平台</h1>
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
        <div>评测环境：生产准入基线 · 合规护栏已开启</div>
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
            {{ useMock ? '准入基线视图 · 支持沙盒实时校验' : '集群实时联调中' }}
          </span>
        </div>
      </header>

      <main class="content-body">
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
