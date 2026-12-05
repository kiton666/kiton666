# 你好，我是潘慧林（Pan Huilin）👋

上海理工大学 · 人工智能 · 本科（2026 届）。方向：**AI 应用 / LLM 工程**，偏后端实现与可复现评测。

一句话：**把 LLM 放进有边界的系统里** —— 模型负责理解与建议，规则负责金额、权限和状态。

## 项目

### [ContractGuard](https://github.com/huilinpan/contractguard) · 合同条款审查 RAG

`Python` `PyMuPDF` `BM25 + 向量` `Cross-Encoder` `FastAPI` `Docker`

- 367 题真实 PDF 页码级评测：条款命中 **100%**、页码命中 **100%**、事实覆盖 **99.6%**
- 抽取式回答，整条条款引用 + 页码定位；检索不到 / 槽位不对 / 缺属性词时**三门槛拒答**，降低「有引用但答错」
- 扫描件 OCR 专项 51 题单列；158 条 pytest + ruff + 评测门禁

[代码](https://github.com/huilinpan/contractguard) · [在线 Demo](https://contractguard-s4gf.onrender.com)

### [ClaimFlow](https://github.com/huilinpan/claimflow) · 企业费用报销审批 Agent

`Python` `FastAPI` `PostgreSQL / SQLite` `Redis + RQ` `Prometheus + Grafana`

- 「规则护栏 + LLM 建议」架构：模型越权自动通过会被代码级拦回，并留 `proposed` / `guardrail_reason` 逐例证据
- 真实 `deepseek-chat` 500 条：**500/500**、参数正确率 **100%**、护栏拦截 **0**；80 条对抗集 **80/80**
- 报告带 prompt / 数据集 SHA-256，可复现；138 条 pytest + CI 门禁

[代码](https://github.com/huilinpan/claimflow) · [在线 Demo](https://claimflow-tgd4.onrender.com/ui/)（账号 `u_emp` / `demo123`）

## 技术栈

**LLM 应用**：工具调用、Prompt 工程、护栏与越权拦截、多轮状态机
**RAG**：条款解析、混合检索（BM25 + 向量 + RRF）、Cross-Encoder 重排、引用与拒答
**评测**：规则 / mock / 真实模型三列对比、置信区间、混淆矩阵、LLM-as-Judge、数据集版本化
**后端**：Python、FastAPI、PostgreSQL + pgvector、Redis + RQ、Docker、Prometheus + Grafana
**工程**：pytest、GitHub Actions、Docker Compose

## 在看的机会

后端开发 / AI 应用（LLM 工程）岗位，上海优先。

> 两个 Demo 都部署在 Render 免费实例上，15 分钟无访问会休眠，首次打开需等 30–60 秒。
> 所有指标来自仓库内的评测报告（`data/*_eval*.json` / `eval/reports/*.json`），不含 mock 冒充实测的数字。
