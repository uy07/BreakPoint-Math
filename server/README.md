# fc-qwen-proxy —— 断点 · 千问代理（阿里云 FC + 百炼）

> 通用版已独立开源：https://github.com/uy07/fc-qwen-proxy

一个**零依赖**的 Node.js 函数：把 App 的请求转发给百炼（DashScope）的千问，
用环境变量保存 API Key，并在响应里加 `Access-Control-Allow-Origin: *`。
一次同时解决 **Key 泄露** 和 **浏览器 CORS** 两个问题。

App 调用约定（已内置，不用改前端）：

```
POST {FC 公网地址}/api/chat
{ "messages": [...], "temperature": 0.2, "model": "可选" }
→ 200 { "choices": [{ "message": { "content": "..." } }] }
```

带图片时 `messages[].content` 会是 `[{type:'text'},{type:'image_url',image_url:{url:'data:image/png;base64,...'}}]`，
本函数会自动改用视觉模型（默认 `qwen-vl-max`）。

---

## 一、拿百炼 API Key

1. 打开百炼控制台：https://bailian.console.aliyun.com/ （需登录阿里云账号并开通「百炼」）
2. 右上角「API-KEY」→ 创建我的 API-KEY → 复制（形如 `sk-xxxxxxxx`）。
   同一个 Key 也适用于 DashScope 的 OpenAI 兼容模式，无需另开。

## 二、在 FC 控制台建函数（约 5 分钟）

1. 打开函数计算控制台：https://fc.console.aliyun.com/ → 创建函数。
2. 选择 **Web 函数**（推荐；如果只有「HTTP 函数」也能用，代码会自动识别）。
3. 运行环境：**Node.js 20**（Node 18 也可以）。
4. 代码：把本目录的 `index.js`、`package.json` 贴上（在线编辑即可，无需 `npm install`，代码零依赖）。
5. 环境变量（函数配置 → 环境变量）：
   - `DASHSCOPE_API_KEY` = 你的百炼 Key（**必填**）
   - `QWEN_MODEL` = `qwen-plus`（可选，默认就是它）
   - `QWEN_VL_MODEL` = `qwen-vl-max`（可选，带图片时用）
   - `DASHSCOPE_BASE` = 默认北京地域；国际站填 `https://dashscope-intl.aliyuncs.com/compatible-mode/v1`
6. 函数配置：
   - 超时时间：**60 秒**（默认 3 秒肯定不够，模型一次要几秒到几十秒）
   - 内存：**512 MB** 够用
7. 触发器：给函数加一个 **HTTP 触发器**，认证方式选「**无需认证**」（Key 在服务端，前端不需要凭据）。
8. 复制函数的公网访问地址，形如：

```
https://qwen-proxy-xxxx.cn-hangzhou.fcapp.run
```

### 如果只有「自定义运行时」可选（没有 Node.js 内置运行时）

有些地域/账号在创建函数时，运行环境下拉里只有「自定义运行时（Debian 10/11/12）」或「MCP 运行时（Node.js 20/22）」。这时也能用，只是多配两项：

1. 运行环境：选「自定义运行时」或「MCP 运行时（Node.js 22）」都行（MCP 运行时已内置 Node，推荐）。
2. 代码：照样贴 `index.js` + `package.json`。
3. 函数配置 → 基础配置，额外填：
   - **启动命令**：`node index.js`
   - **启动参数**：留空
   - **监听端口**：`9000`
4. 其余（环境变量、超时 60 秒、HTTP 触发器「无需认证」）与上面相同。

原理：自定义运行时默认用 `/code/bootstrap` 启动，代码包里没有就会报
`CAFileNotFound: Failed to start function instance with custom_command '/code/bootstrap'`。
`index.js` 末尾已内置「直接启动 HTTP 服务」的入口（`require.main === module` 时监听 `0.0.0.0:9000`），
所以把启动命令改成 `node index.js` 即可；在内置运行时下这段不会执行，两种模式通用。

## 三、托管前端（推荐：一个函数同时发页面和 API）

本函数还带了一个静态路由：用 `GET /` 或 `GET /index.html` 访问时，会把代码包里的 `index.html` 原样返回（`text/html`）。所以可以不用任何额外的静态托管，直接在同一个 FC 函数里把整个应用跑起来：

1. 代码页里**新建文件** `index.html`（和 `index.js` 同级），把 `断点-数学学习诊断智能体-v9.html` 的全部内容贴进去。
2. 部署（保存并部署）。
3. 浏览器打开函数地址：`https://<你的函数>.cn-hangzhou.fcapp.run/` —— 直接就是应用页面。
4. 页面里的 AI 请求走同一个域名的 `/api/chat`，同源，不存在跨域问题。
5. v9 内置了「自动识别部署在 FC」的逻辑：页面从 `*.fcapp.run` 打开时，如果本地没配置过 FC 地址，会自动把 FC 地址设成当前域名——评委打开就是 AI 模式，不用手动填。

好处：一个公网地址同时是「应用」和「后端」，没有 CORS、没有第三个服务、全部在阿里云上。

## 四、填进 App

1. 打开 App → 右上角「⚙ 模型设置」。
2. 「阿里云 FC 代理地址」填上面的地址（**不要带 `/api/chat`**，App 会自己拼）。
3. 需要读手写/截图时，勾选「该模型支持视觉」。
4. 点「测试连接」，应看到 `✅ 模型已连通`（App 会发一句「只回复两个字：正常」）。

## 四、自测（可选）

本目录带一个不联网的自测脚本（桩掉 fetch，验证路由/CORS/模型选择）：

```bash
node test.js
```

上线后用浏览器或 curl 直接打 FC 地址：

```bash
# 健康检查
curl https://qwen-proxy-xxxx.cn-hangzhou.fcapp.run

# 真正问一句
curl -X POST https://qwen-proxy-xxxx.cn-hangzhou.fcapp.run/api/chat \
  -H "Content-Type: application/json" \
  -d "{\"messages\":[{\"role\":\"user\",\"content\":\"只回复两个字：正常\"}]}"
```

看到 `{"choices":[{"message":{"content":"正常"}}]}` 就通了。

## 五、常见问题

| 现象 | 原因 / 处理 |
|---|---|
| App 报 `HTTP 404` | 地址多写了 `/api/chat`，或函数没绑 HTTP 触发器 |
| App 报 `HTTP 403` / `InvalidApiKey` | `DASHSCOPE_API_KEY` 没配、配错，或 Key 未开通百炼 |
| App 报 `model not found` | 模型名写错；`qwen-plus` / `qwen-max` / `qwen-vl-max` / `qwen-vl-plus` 可用 |
| 带图片报错 | 没勾「模型支持视觉」，或显式填了非视觉模型名 |
| 一直转圈后超时 | FC 超时时间还是默认 3 秒，改成 60 秒 |
| 控制台报 `Cannot find module 'node:...'` | 运行环境选了 Node 16 以下，换成 Node 18/20 |
| 控制台报 `CAFileNotFound` / `Failed to start function instance with custom_command '/code/bootstrap'` | 运行环境是「自定义运行时」但没设启动命令：按上面「自定义运行时」一节，启动命令填 `node index.js`、监听端口 9000；或改用内置运行时 Node.js 22 |
| 跨域报错 | 本函数已带 CORS 头；若前面套了 CDN/自定义域名，确认没把响应头吃掉 |

## 六、安全提示（比赛演示够用，上线前再看）

- Key 只存在 FC 环境变量里，前端和 localStorage 都拿不到。
- 公网地址谁都能调（会消耗你的额度）。比赛演示可以接受；如要收紧，可在 FC 前面加「函数 URL 签名」或自建 token 校验，但那样前端要同步改。
- 请求体里带 base64 图片会比较大，建议上传前压缩到 **1 MB 以内**（FC 请求体默认上限约 6 MB）。
