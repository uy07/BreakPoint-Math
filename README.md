# 断点 · 数学学习诊断智能体（BreakPoint）

> 天池 Qoder 高校创造力大赛 · StudyHack 赛道参赛作品
> **在线体验**：https://breakpoint-math-ikvnhqhnavy.qoder.zone

「断点」不是判对错的刷题工具，而是定位你推导中**第一个失效的步骤**：先让你说思路，再指出断点、给出原因和修正路径，然后用变式题把同一个漏洞补上。

![首页](docs/images/首页全貌01.png)

## 功能

- **5 步闭环**：题目 → 说思路 → 诊断 → 变式训练 → 学习报告。
- **双引擎**：离线规则（关键词 + 错误模式 + 抑制表）保底；配置模型后走 LLM 结构化诊断（通义千问 `qwen-plus` / 视觉 `qwen-vl-max`）。
- **32 个知识点**：高数 17 / 线代 8 / 概率 7，带前置依赖与常见错误规则。
- **等价判分**：小数/分数、去括号、换元、不定积分差常数等离线等价判断。
- **三档变式**：基础 / 巩固 / 挑战，配三级提示、退阶训练、自评申诉。
- **重写验证**：改对断点步骤后二次诊断，确认真的补上了。
- **漏洞图与报告**：SVG 知识点漏洞图、上游溯源、错题链、Markdown/PDF 学习报告。
- **闯关模式**：12 大关 32 小关，极简 / 游戏双模式，进度可存档。
- **Key 不进浏览器**：前端只调自己的 FC 代理，API Key 只存在函数计算的环境变量里。
- **后端已独立开源**：[fc-qwen-proxy](https://github.com/uy07/fc-qwen-proxy)（通用千问/OpenAI 兼容代理，9 项自测）。

## 架构

```text
浏览器（app/index.html，单文件，零构建）
        │  POST /api/chat（OpenAI 兼容格式）
        ▼
阿里云函数计算 FC（server/index.js，零依赖 Node）
        │  HTTPS
        ▼
百炼 DashScope · qwen-plus / qwen-vl-max
```

- 前端：单文件 HTML，离线规则模式可直接打开；AI 模式在「⚙ 模型设置」里填 FC 代理地址。
- 后端：一个零依赖 Node 函数，负责转发、CORS、模型选择，Key 只读 `DASHSCOPE_API_KEY` 环境变量。
- 部署：Qoder Sites（前端）+ 阿里云 FC（后端）；也可以把前端 `index.html` 直接放进 FC 同源托管。

## 目录

```text
app/index.html          # 单文件应用（v11，零构建）
server/                 # 阿里云 FC 千问代理（零依赖）
  index.js
  index.html            # 同源托管副本（与 app/index.html 相同）
  test.js               # 不联网自测：路由 / CORS / 模型选择
  package.json
  README.md             # FC 部署与常见问题
docs/                   # 作品帖、开发日志、演示脚本、分镜、口播
  images/               # 截图
README.md
LICENSE
```

## 快速开始

1. **离线试玩**：直接用浏览器打开 `app/index.html`，不配模型也能用规则诊断。
2. **AI 模式**：按 [`server/README.md`](server/README.md) 部署 FC 代理，然后在 App 右上角「⚙ 模型设置」填 FC 地址（不要带 `/api/chat`）。
3. **自测**：

```bash
cd server
node test.js
```

无构建步骤、无前端依赖；Node 18+ 即可跑代理。

## 部署

- **前端**：Qoder Sites / 任意静态托管，上传 `app/index.html` 即可。
- **后端**：阿里云函数计算 Web 函数，Node.js 20，超时 60 秒，HTTP 触发器「无需认证」，环境变量 `DASHSCOPE_API_KEY`。详见 [`server/README.md`](server/README.md)。
- **安全提示**：公网 FC 地址谁都能调，会消耗额度；比赛演示可接受，正式上线建议加函数 URL 签名或 token 校验。

## 已知限制

- 还没有系统评测集：目前靠人工案例验证，尚未做 30–50 条金标集的准确率统计。
- 还没有 RAG / Agent：诊断是「离线规则 + Prompt + 结构化 JSON」，不是知识库检索；后续计划补教材 RAG、工具调用和评测。
- 公网代理没有限流/鉴权，仅适合比赛演示。

## 开发方式（如实披露）

主体代码由 Qoder AI Agent 生成；作者负责需求定义、交互与规则设计、4 个根因 bug 的定位与修复（闯关死锁、白屏、漏洞图 TDZ、导出按钮 null 守卫）、回归验收与部署。DSH 及其他 AI 助手用于代码审查、根因分析与文档校对。

## 文档

- [作品帖](docs/作品帖.md)
- [开发日志](docs/开发日志-README.md)
- [演示脚本](docs/演示脚本.md)
- [演示分镜](docs/演示分镜.md)
- [口播台词](docs/口播台词.md)
- [FC 代理部署说明](server/README.md)

## 截图

![闯关地图](docs/images/断点闯关地图.png)
![知识点漏洞图](docs/images/知识点漏洞图.png)

## License

MIT，见 [LICENSE](LICENSE)。
