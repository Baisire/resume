# 白敬豪

**AI Agent / LLM 应用工程师（实习）**

📱 15047822715 · ✉️ bjh2708539992@outlook.com · 📍 宜宾

---

## 个人简介

1 年 LLM 应用落地经验，专注 AI Agent 产品搭建与调优。独立完成多个 Agent 项目，涵盖 Coze 智能体搭建、知识库路由设计、RAG 替代方案、多模态内容处理等方向。擅长 Prompt 工程与业务流程拆解，具备从需求分析到产品上线的全流程交付能力。

---

## 教育背景

**四川轻化工大学** · 电子信息工程 · 本科
2025.09 - 2029.06

---

## 专业技能

- **编程语言**：Python（熟练）、JavaScript（熟悉）
- **LLM / Agent 框架**：Coze 智能体平台、LangChain、LangGraph、Prompt 工程与调优
- **RAG / 知识库**：结构化知识库路由设计、向量检索优化、幻觉治理
- **后端 / 框架**：Django、FastAPI、微信小程序云开发、Celery、WebSocket
- **部署 / 运维**：Docker、K8s、Nginx、微信云托管、CI/CD
- **AI / 视觉**：YOLO / ONNX Runtime、OCR、LaTeX、Google AI Studio
- **其他**：Git、Obsidian MCP、Notion API、Chrome Extension 开发

---

## 项目经历

### 短视频编导智能体 · Coze Agent + 微信小程序
*2026.04 - 2026.06 · 个人项目*

**项目描述**：面向中小实体店老板的短视频脚本创作 AI 智能体，基于结构化知识库提供创作指导、直播建议、获客策略等服务，通过微信小程序对外交付。

**技术栈**：Coze 扣子平台、微信小程序云开发、Python、Markdown 知识库、YAML 索引路由

**核心工作**：

- **设计结构化索引路由方案替代传统 RAG**：针对方法论类文档，RAG 自动分块会割裂上下文、检索不精准的问题，设计基于 `index.yaml` 的章节级路由索引，将路由表嵌入 System Prompt，让 Agent 自主判断命中文档与章节后按需加载完整内容，召回准确率显著提升
- **构建 5 文档结构化知识库**：将短视频创作、直播合规、IP 获客、私域运营、团队管理 5 个领域知识整理为 Markdown 文档，设计跨文档引用关系（`cross_refs`），形成"战略→创作→直播→私域→团队"业务链路闭环
- **Coze Bot 全流程配置**：编写结构化 System Prompt（角色定义 + 路由规则 + 回答规范），配置知识库（自定义分块 + 混合检索）、插件（脚本保存 / 历史查询）、工作流编排（大纲生成 → 脚本撰写 → 格式校验 → 条件重写）
- **微信小程序对接 Coze API**：开发云函数 `callCozeAgent`，封装 PAT Token 鉴权、流式响应、频率限制（5 次/分钟）、配额校验、敏感词二次过滤，前端实现表单引导创作 + 自由对话双模式
- **性能优化**：模型分级调用（大纲用 Lite、撰写用 Pro）、知识库按需触发（纯创作不检索）、SSE 流式返回首字 <1s、对话超 8 轮自动压缩上下文

### 抖音视频知识管理 Pipeline · Python + AI + Obsidian
*2026.02 - 2026.04 · 个人项目*

**项目描述**：自动化视频知识提取流水线，输入抖音链接，自动提取元数据与 OCR 内容，经 AI 分析生成结构化笔记，通过 Obsidian MCP 自动归档到对应主题文件夹。

**技术栈**：Python、OCR、AI Prompt 工程、Obsidian MCP、JSON 结构化输出

**核心工作**：

- **开发端到端 Python Pipeline**：实现 URL 校验 → 元数据提取 → AI 提示词生成 → 笔记模板填充 → 本地备份的完整流程，支持命令行参数（`--metadata-only` / `--ocr-text` / `--ai-output`）灵活组合
- **设计 AI 分析 Prompt**：输出结构化为核心总结、知识点清单、观看建议（可仅读报告 / 建议观看原视频）、主题分类（嵌入式 / AI / 销售 / 思维认知等 6 类）、可执行行动清单 5 个维度
- **AI 输出解析器**：编写健壮的 `parse_ai_output` 函数，基于 Markdown 标题分节解析，处理模糊匹配、缺省值兜底、格式异常等边界情况
- **Obsidian 自动集成**：通过 MCP 在 `0-Inbox` 创建笔记（文件名 `日期_标题.md`），自动填充 frontmatter（tags / 主题 / 视频来源 / 日期），并追加到对应主题 MOC 索引

### 沉浸式视频笔记助手 · Chrome Extension
*2025.12 - 2026.02 · 个人项目*

**项目描述**：浏览器扩展，用户观看视频时截图，AI 自动识别文字、图表、代码块和数学公式，生成结构化 Markdown 笔记并同步至 Notion。

**技术栈**：Chrome Extension API、Google AI Studio、Notion API、LaTeX、JavaScript

**核心工作**：

- **Chrome 扩展开发**：实现 content script 注入、background service worker、侧边栏 UI，支持 Edge 及 Chromium 浏览器
- **AI 多模态视觉识别**：设计 Prompt 让 AI 从截图中提取文字（含模糊纠错）、图表描述、代码块、数学公式（转换为 LaTeX 格式），输出为标准化 JSON 结构
- **Notion 笔记同步**：通过 Notion API 自动创建页面，将 LaTeX 公式转换为 Notion equation block，支持行内公式（`$...$`）与块级公式（`$$...$$`）渲染
- **产品迭代**：v1.0 完成核心截图识别功能 → v1.1 增加侧边栏收缩悬浮按钮 → v1.2 适配 Edge 浏览器 → v1.3 增加任务批量删除与数学公式自然显示

---

## 自我评价

- **Agent 工程实战**：不局限于调用 API，深入 Agent 内部机制——设计知识库路由替代 RAG、工作流多节点编排、上下文压缩策略、调用成本优化
- **全栈交付能力**：从 Prompt 设计、后端逻辑到前端交互独立完成，具备将 AI 能力封装为可用产品并上线的完整经验
- **结果验证意识**：每个项目均设有调试清单与评测用例，关注输出格式稳定性（95%+）、响应延迟、幻觉控制等可量化指标
