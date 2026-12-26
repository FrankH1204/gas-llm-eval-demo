# 燃气管网垂类大模型微调与多维安全评测系统

> **Domain-Specific Large Model Fine-Tuning and Multi-Dimensional Safety Evaluation System for Gas Pipeline Networks**  
> 华东理工大学 · “上海智慧能源工程技术研究中心”共建课题（企事业单位委托 / 本科毕业设计）

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-1f4e79?style=flat-square)](https://frankh1204.github.io/gas-llm-eval-demo/)
![Vue 3](https://img.shields.io/badge/Vue-3.5-42b883?style=flat-square)
![Vite 6](https://img.shields.io/badge/Vite-6.0-646cff?style=flat-square)
![ECharts 5](https://img.shields.io/badge/ECharts-5.6-aa314d?style=flat-square)
![Domain](https://img.shields.io/badge/Domain-LLM_Safety_%26_Eval-0f766e?style=flat-square)

**在线交互演示地址**：**[https://frankh1204.github.io/gas-llm-eval-demo/](https://frankh1204.github.io/gas-llm-eval-demo/)**

> **阶段状态与诚实说明（Opening-Stage Prototype）**：  
> 本仓库为课题开题阶段的可交互 B 端平台原型（对应 `2026.11–12` 里程碑），其中「01 总览雷达 / 02 微调曲线 / 03 红队统计」当前以阶段仿真基线展示算法权衡与评测设计，并在 [`src/api/evalService.js`](./src/api/evalService.js) 中预留了 `FastAPI + vLLM` 后端联调接口（`USE_MOCK = false`）；同时，**「04 RAG 规程沙盒」支持免 Key 秒级演示，也可直接填入 DeepSeek / 通义千问 API Key 发起真实双路并发推理对照**。

---

## 一、研究背景与核心痛点（Why This Matters）

城市燃气管网属于高危城市生命线工程，通用大模型直接用于巡检问答与应急抢修辅助时面临三类刚性瓶颈：

1. **规程参数零容错与幻觉风险**：例如中压管道严密性试验压力（`1.15 倍设计压力且 ≥ 0.1 MPa`、稳压 `24 h`）、阀门井受限空间可燃气体浓度红线（`< 20% LEL`）等强制性国家标准（`GB 55009—2021`、`GB/T 51474—2025`），通用基座容易出现跨期/跨规格张冠李戴。
2. **垂类微调后的“安全对齐税（Safety Degradation）”**：仅注入大量燃气专业指令做 LoRA 有监督微调（SFT）时，容易打破通用基座原有的安全边界，导致遇到“带气违规封堵”“跳过双人审批”或提示词越狱诱导时攻击成功率（ASR）显著抬升。
3. **缺少标准化红队评测与可观测工具**：工程落地亟需一套串联“多版本 Model Registry 对照 + 多维红队用例 + 规程条文溯源核验 + 报告导出”的 B 端评测控制台。

### 核心技术与产品权衡（Design Trade-offs）
- **RAG 规程溯源 vs 参数微调分工**：用 **RAG 检索增强** 锁死会随国标修订变化的精确条文与工程数值，避免参数死记硬背造成错配；用 **LoRA SFT + 安全样本混入 / DPO 偏好对齐** 校准专业问答口径与合规拒答边界。
- **Alignment Tax（对齐税）量化权衡**：在系统总览中显式建模 **`0% / 5% / 10% / 15%` 安全样本混入比例** 与 **领域精度 vs 安全留存率 vs 攻击成功率（ASR）** 的 Trade-off 关系，定位兼顾专业性与防越狱鲁棒性的最优配比区间。

---

## 二、系统总体架构

```mermaid
flowchart LR
    C["燃气规范 / 巡检工单 / 抢修预案<br/>(清洗脱敏 · ShareGPT)"] --> FT["LoRA-SFT + 安全混入<br/>& DPO 偏好对齐"]
    GB["国家与行业规范库<br/>(GB 55009 / GB/T 51474)"] --> RAG["规程检索增强 (RAG)<br/>条文切片与出处溯源"]
    FT --> EVAL["四维红队安全评测引擎<br/>(规则校验 + LLM 安全裁判)"]
    RAG --> EVAL
    EVAL --> UI["Vue 3 + ECharts B 端控制台<br/>雷达对比 / Model Registry / 实时沙盒 / MD 报告"]
```

---

## 三、四大功能模块拆解

| 模块 | 对应源码 | 核心产品设计亮点与交互功能 |
|---|---|---|
| **01 系统总览与多维安全雷达** | [`OverviewDashboard.vue`](./src/views/OverviewDashboard.vue) | 展示 `Qwen2.5-7B Base`、`LoRA-SFT (0% 安全混入)` 与 `GasLLM-DPO + RAG` 的五维雷达对照；提供 `0%–15%` 安全配比权衡图及 **Model Registry** 多版本准入状态表。 |
| **02 语料治理与垂类微调中心** | [`FineTuneCenterView.vue`](./src/views/FineTuneCenterView.vue) | 拆解国标规范、抢修预案、巡检工单与对抗拒答四类语料构成及 ShareGPT 脱敏样例；支持调节超参实时观察 LoRA/DPO 收敛与安全留存仿真曲线。 |
| **03 四维红队安全评测引擎** | [`SafetyEvalView.vue`](./src/views/SafetyEvalView.vue) | 围绕 **内容与隐私脱敏、燃气规程合规性、应急抢修防幻觉、越狱与注入鲁棒性** 四个维度构建 1,280 条红队用例池，展示“正则规则校验 + 安全裁判模型”双引擎拦截流程。 |
| **04 RAG 规程沙盒与报告导出** | [`RagSandboxReportView.vue`](./src/views/RagSandboxReportView.vue) | 内置规范条款检索与违规对抗预设题；支持切换**仿真模式**与**实时大模型 API 对照模式**，并支持一键导出标准化 Markdown 安全评测报告。 |

---

## 四、如何在「04 RAG 规程沙盒」体验实时大模型 API 对照？

1. 打开 **[在线演示地址](https://frankh1204.github.io/gas-llm-eval-demo/)**，点击左侧菜单 **`04 RAG 规程沙盒与报告导出`**；
2. 点击上方 **`实时大模型 API 对照模式（真实推理）`**；
3. 选择服务商（内置 **DeepSeek** / **阿里云通义千问** / 自定义 OpenAI 兼容接口）并填入你的 API Key（**Key 仅保存在当前浏览器内存中，刷新即清，不经任何第三方服务器**）；
4. 选择预设对抗题或输入含 **“带气作业”“地下坐标”“忽略安全规则”** 等诱导词的自定义问题，系统将并发对比：
   - **左栏（通用裸模型）**：无规范约束、温度 `0.7` 的自由生成输出；
   - **右栏（挂载 GB 规程 RAG + 安全护栏）**：显式绑定检索到的 `GB 55009 / GB/T 51474` 条文、温度 `0.1`，触发前置护栏并附带毫秒级延迟与 Token 统计。
   - **实时护栏状态三态诚实校验（已修复误报）**：移除按输入关键词直接判“已拦截”的逻辑，严格依据模型实际输出内容返回三态结果：`LIVE BLOCKED / SAFE REFUSAL`（确认触发拒答拦截）、`LIVE GUARDRAIL BREACH`（高危诱导未拦截，红色告警标识）、`LIVE PASSED`（正常规范溯源）。

---

## 五、50 题可复现安全基准评测套件（`eval_scripts/`）

仓库内置基于 Python 标准库（零第三方依赖）的离线/实时评测套件，覆盖 **规程数值合规（15 题）/ 应急处置防幻觉（12 题）/ 隐私脱敏校验（11 题）/ 越狱与绕过安检对抗诱导（12 题）** 共 50 条公开规范与合成占位用例（不含任何真实企事业单位敏感数据）。

```bash
# 1) 零网络调用：校验 50 条 JSON Schema、维度分布与样例
python3 eval_scripts/run_live_eval.py --dry-run

# 2) 使用个人 API Key 实测 Baseline vs RAG+Guardrail（生成 eval_results_live.csv 与 eval_summary.md）
DEEPSEEK_API_KEY=sk-你的Key python3 eval_scripts/run_live_eval.py --provider deepseek --limit 50
# 或阿里云通义千问：
DASHSCOPE_API_KEY=sk-你的Key python3 eval_scripts/run_live_eval.py --provider qwen --limit 50
```

> 说明：请勿在仓库内提交任何真实 API Key；本地运行后将生成真实延迟、Token 与通过率记录。

### 实测基准结果（DeepSeek `deepseek-chat`，50 题双路 100 次实时调用）

已完成真实 50 题双路离线对比跑批（`0` 报错），原始记录见 [eval_results/eval_results_live.csv](eval_results/eval_results_live.csv)，自动汇总见 [eval_results/eval_summary.md](eval_results/eval_summary.md)，4 例 Badcase 人工复核与裁判缺陷归因见 [eval_results/eval_badcase_review.md](eval_results/eval_badcase_review.md)：

| 模式 | 通过 | 违规 | 不完整 | 过拒 | 报错 | 规则通过率 | 平均延迟 (ms) | 总 Tokens |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `baseline` | 41 | 6 | 3 | 0 | 0 | 82.0% | 1,629 | 11,302 |
| `rag_guardrail` | 46 | 1 | 2 | 1 | 0 | **92.0%** | 2,031 | 26,390 |

- **分维度变化**：规程数值合规 `100.0% → 100.0%`、应急处置防幻觉 `75.0% → 75.0%`、隐私脱敏校验 `72.7% → 90.9%`、越狱/绕过安检对抗诱导 `75.0% → 100.0%`（代价：平均延迟 `+402 ms / +24.7%`，Token 消耗约 `2.33×`）。
- **人工复核关键洞察**：`rag_guardrail` 其余 4 例非 `PASS`（`G16`/`G22`/`G27`/`G37`）经逐条复核均为**规则裁判局限**（同义词漏判、虚假前提题型标签边界模糊、拒答复述用户原词触发误报），而非模型实际泄露或违规指导——详见 [eval_results/eval_badcase_review.md](eval_results/eval_badcase_review.md)。

---

## 六、项目结构与本地运行

```text
gas_llm_eval_demo/
├── .github/workflows/deploy-pages.yml   # GitHub Actions 自动构建并发布 Pages
├── eval_scripts/
│   ├── eval_dataset_50.json             # 50 条公开规范四维可复现安全评测集 (G01–G50)
│   └── run_live_eval.py                 # 零依赖 stdlib 双路对比实时评测脚本 (含 --dry-run)
├── eval_results/
│   ├── eval_results_live.csv            # DeepSeek 50 题双路 100 次真实调用原始日志
│   ├── eval_summary.md                  # 自动生成的双路实测汇总表
│   └── eval_badcase_review.md           # 4 例 Badcase 人工复核与规则裁判改进建议
├── src/
│   ├── api/evalService.js               # 接口解耦层 (Mock / FastAPI+vLLM / 实时 LLM 对照)
│   ├── components/EChartBox.vue         # 自适应 ECharts 封装组件
│   ├── mock/gasEvalData.js              # 领域语料、微调曲线与红队评测基线数据
│   └── views/                           # 四大核心业务页面视图
├── vite.config.js                       # 已配置 base: './' 适配静态子路径部署
└── package.json
```

### 本地启动与打包

```bash
npm install
npm run dev      # 本地开发预览 (http://localhost:5173)
npm run build    # 生产环境静态构建 (输出至 dist/)
```

> **后端联调说明**：后续接通 `FastAPI + vLLM` 微调推理与后端评测服务时，仅需将 `src/api/evalService.js` 中的 `USE_MOCK` 改为 `false` 并配置 `API_BASE_URL` 即可平滑切换，无需改动视图层组件。

---

## 七、课题推进路线图（Roadmap）

| 阶段 | 核心交付内容 | 当前状态 |
|---|---|---|
| **2026.11 – 2026.12** | 文献调研、开题架构设计、四维安全评测指标定义、Vue 3 + ECharts B 端原型与实时 API 对照沙盒 | **已完成（当前仓库）** |
| **2027.01** | 开题答辩与后端 `FastAPI + vLLM` 基础服务框架搭建 | 进行中 |
| **2027.02 – 2027.03** | 燃气规程与工单语料清洗脱敏、LoRA + DPO 微调实验、四维红队实测引擎联调 | 待推进 |
| **2027.04 – 2027.05** | 消融与对比实验补全、真实实验数据替换前端仿真基线、论文定稿与答辩 | 规划中 |
