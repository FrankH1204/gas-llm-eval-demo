# 燃气管网垂类大模型微调与多维安全评测系统 — 求职作品集公网演示版

本目录是从个人本科毕设前端独立复制并增强的求职作品集版本（原毕设文件夹完全未改动），新增：
1. **诚实原型状态说明条**：清晰区分阶段仿真基线与真实实验推进进度；
2. **「04 RAG 规程沙盒」实时大模型 API 对照模式**：支持切换填入 DeepSeek / 阿里云通义千问 API Key，并发对比「通用裸模型」与「挂载 GB 55009 / GB/T 51474 规程 + 安全护栏」的真实响应、耗时与 Token 消耗；
3. **GitHub Pages / Vercel 一键部署配置**（`vite.config.js` 已配置 `base: './'`，自带 `.github/workflows/deploy-pages.yml`）。

## 本地运行与打包验证

```bash
npm install
npm run dev
npm run build
```

## GitHub Pages 免费公网部署步骤

1. 在 GitHub 新建一个公开仓库（例如 `gas-llm-eval-demo`）；
2. 在本目录执行：
   ```bash
   git init
   git add .
   git commit -m "feat: gas llm safety eval portfolio prototype"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/gas-llm-eval-demo.git
   git push -u origin main
   ```
3. 打开 GitHub 仓库的 `Settings` -> `Pages` -> `Build and deployment` -> `Source` 选 **GitHub Actions**，等待约 1 分钟即可获得公开 `https://<你的用户名>.github.io/gas-llm-eval-demo/` 链接。
