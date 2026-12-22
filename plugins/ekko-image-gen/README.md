# ekko-image-gen

`ekko-image-gen` 是一个面向 Claude Code 的图片生成插件。它通过一个统一命令调用用户配置的 OpenAI-compatible Images API；服务既可以运行在 localhost，也可以是可访问的第三方 HTTPS endpoint。插件支持文生图、粘贴图片后的图生图、多参考图、项目上下文感知落盘、并发 worker、主代理视觉验收，以及默认返回可 Ctrl/Cmd+点击的临时本地 HTTP 预览链接。

## 能力

- 唯一用户命令：`/ekko-image-gen:generate`
- 文本输入调用 `POST /v1/images/generations`
- 当前消息附图、本地路径或 URL 调用 `POST /v1/images/edits`
- Claude Code 粘贴图片可直接作为 multipart 参考图上传
- 主代理根据当前项目、已有目录和任务上下文决定输出位置
- 一个提示词可通过逻辑 `count: 1-4` 生成多个变体；runner 会根据高级 provider cap 或实际短返回自动拆分请求
- 多个独立素材可由受控的叶子 `image-worker` 并行生成
- 主代理按 job 分配模型档位：批量素材走速度档，主视觉、大尺寸高细节图和需保留参考图特征的编辑升到质量档；同一批次可以混档
- 主代理读取实际图片、检查质量并定向重试
- 输出图片预览、绝对路径、临时 `http://127.0.0.1` 点击预览链接、兼容性 `file:///` 元数据和服务 URL
- 本地 `file://` 链接是否可用取决于 Claude Code 渲染器和终端宿主；默认交互改用普通 HTTP 链接，用户 Ctrl/Cmd+点击后由浏览器显示图片
- 预览 helper 不自动启动浏览器、图片查看器或编辑器；链接带随机 token，只绑定 loopback，并在 15 分钟后自动失效

## 结构

```text
plugins/ekko-image-gen/
├── .claude-plugin/plugin.json
├── agents/image-worker.md
├── skills/generate/
│   ├── SKILL.md
│   └── references/
│       ├── output-placement.md
│       └── request-schema.md
├── scripts/
│   ├── image-gen.mjs
│   └── preview-image.mjs
├── tests/
│   ├── image-gen.test.mjs
│   └── preview-image.test.mjs
└── README.md
```

`image-worker` 是叶子代理，只拥有 `Read` 与 `Bash`，不能派生更多 Agent。主代理默认最多同时启动 4 个 worker；runner 还通过用户级原子槽限制跨进程并发。同一逻辑 job 的拆分请求按顺序执行，不同 job 继续在这些边界内并发。

## 前置条件

- Claude Code 2.1 或更新版本
- Node.js 18 或更新版本；本仓库验证环境为 Node.js 22
- 可访问的 OpenAI-compatible Images API，可使用 localhost 或第三方 HTTPS 服务；示例默认 `http://localhost:3050/v1`
- 服务对应的有效 API Key

已验证的服务能力：

- `POST /v1/images/generations`
- `POST /v1/images/edits`
- 文生图与 multipart 图生图均已对真实 endpoint 验证；模型名由解析层从服务目录得出，不写死在代码里
- `quality` 支持 `auto / low / medium / high / xhigh / max`；`xhigh` 与 `max` 是 GPT Image 2.5 新增档位，早于 2.5 的服务会在上游拒绝
- 服务商私有参数通过 `extraParams` 原样透传，插件不实现任何一家的私有字段；默认不发送任何额外字段，由服务商使用自己的默认值（例如 GPT Image 2.6 的 `complexity` 默认 `high`）；需要取舍时按 job 设置，只有每个请求都必须带的字段才写进配置。保存的文件按**实际字节**命名并报告 `format`
- GIF 动图：用户明确要动图时，agent 只在该 job 上加 `extraParams.output_format = "gif"`；服务商返回 GIF 时存为 `.gif`，拒绝或退回静态图时如实报告。帧数、尺寸、节奏由服务商决定
- 透明背景、WebP / JPEG、压缩率、改图保真：用户的要求明确对应时，agent 只在该 job 上加 `background`、`output_format`、`output_compression` 或 `input_fidelity`。结果里的 `format` 与 `hasAlpha` 按实际字节得出，用来核对服务商是否照做
- 局部重绘：改图 job 可带 `mask`（带透明通道的 PNG，与第一张参考图同尺寸，透明区域为要修改的部分）；格式、透明通道或尺寸不符时在本地报 `invalid_image`，不发请求
- 不支持 SVG：实测网关会拒绝或静默返回位图
- 可配置的模型 fallback；较早的兼容服务也验证过 `plus-codex-gpt-image-2` 与 `codex-gpt-image-2`
- 逻辑 `n` / `count` 范围 `1-4`；可按高级 provider cap、真实短返回，或上游对 `n` 参数的直接拒绝，自动拆成串行单图请求
- 多参考图使用 OpenAI 文档约定的重复 `image[]` multipart 字段；单参考图保留已验证的 `image` 兼容路径
- GPT Image 默认返回 `b64_json`；runner 也可处理服务返回的 HTTP(S) 图片 URL，标准请求不发送旧式 `response_format`

**代码里没有任何写死的模型名。** 模型名由服务商定义、每代都会过期，所以 runner 按 endpoint 逐个解析：

1. 用户配置的 `models`；
2. 该 endpoint 上次成功使用、且仍在目录中的模型；
3. 服务自己在 `GET /v1/models` 里声明为图像能力的模型，按 `created` 由新到旧。

第 3 步只认服务声明的**能力字段**（`architecture.output_modalities`、`model_info.mode` 等），不认模型名，因此 Flux、Seedream、Imagen 这类完全不同的家族同样适用；只看输出模态，视觉聊天模型仅支持图片输入不算。目录完全不声明模态时不做猜测，直接返回 `model_unresolved`，并在 `details.availableModels` 里附上完整目录交给上层决定。

名称比较使用归一化形式（小写、去掉前导命名空间段与结尾 `-YYYY-MM-DD` 快照），所以配置 `gpt-image-2` 能命中目录里的 `openai/gpt-image-2`，实际发送的仍是目录里的原始 id。

runner 只对上游、限流、可用性或模型相关错误执行模型回退；认证、内容或普通参数错误不会被掩盖。

服务商通常会提供一个偏速度的日常档和一个渲染精度更高、编辑控制更强的质量档。档位由主代理按 job 决定，依据是解析出的链和服务目录，而不是记住的模型名；用 `/ekko-image-gen:generate` 生成、用 `/ekko-image-gen:models` 查看当前 endpoint 实际提供什么。升档通过 job 的 `model` 字段生效并保留后续 fallback。升档的代价是延迟而不是价格，所以默认只升少数决定成品观感的素材，不整批升档。

支持从服务前端提取的 `1:1`、`2:3`、`3:2`、`3:4`、`4:3`、`9:16`、`16:9` 比例和 `1k / 2k / 4k` 组合，也支持显式 `WIDTHxHEIGHT`。4K 是请求层级；实测上游可能返回相同比例但较小的实际像素，部分网关则完全忽略 `size`，无论传哪个预设都返回固定尺寸与固定方向。因此 runner 会报告真实宽高与 `sizeMatched`，不会虚报精确 4K；在这类服务上只能通过提示词引导构图。

## 用户级配置

创建 `~/.claude/ekko-image-gen.local.json`。Windows 对应路径通常为 `%USERPROFILE%\.claude\ekko-image-gen.local.json`。

```json
{
  "baseUrl": "https://your-openai-compatible-service.example/v1",
  "apiKey": "replace-with-local-key"
}
```

普通用户只需填写 `baseUrl` 和 `apiKey`。`baseUrl` 可以是 localhost，也可以是第三方 HTTPS endpoint；明文 HTTP 只允许 `localhost` 或 loopback 地址，避免把 API Key、提示词和参考图片发送到非本地明文连接。配置每次调用时重新读取，不需要重启 Claude Code；非空环境变量可以覆盖 JSON，空字符串或纯空白值会被忽略。模型、尺寸、并发和 provider 能力都有可用默认值，完整高级字段见 `skills/generate/references/request-schema.md`。

`maxImagesPerRequest` 是可选的服务商单次请求能力上限，默认 `4`，有效范围 `1-4`。即使不配置，runner 发现上游短返回时也会根据实际 `data.length` 自动安排有界 follow-up，只补齐原始逻辑 `count`；已知服务能力时可以显式设置该字段减少一次探测请求。

`maxOutputBytes` 是可选的单张输出上限，默认 50 MiB。base64 输出在解码后检查，服务返回的图片 URL 则按流式字节数限制。Images API 的 JSON 响应也会在解析前流式限制：runner 按 `maxOutputBytes`、本次请求图片数、base64 膨胀和 64 KiB 元数据预算推导上限，超限返回 `response_too_large`，且不会重试或切换模型。

标准请求默认不发送 `history_disabled`。只有在服务商明确支持该扩展时，才在具体 job 中显式设置布尔字段 `historyDisabled`。

不要把真实 API Key 写入插件目录、项目仓库、提示词、测试夹具或日志。

## 使用

### 文生图

```text
/ekko-image-gen:generate 生成一张像素风红色治疗药水图标，透明背景，用于当前游戏项目的背包 UI
```

### 粘贴图片后图生图

在同一条 Claude Code 消息中粘贴图片，然后输入：

```text
/ekko-image-gen:generate 保留主体身份，把场景改成赛博朋克雨夜；输出到当前前端项目最合适的图片资源目录
```

### 显式目录

```text
/ekko-image-gen:generate 生成三种角色头像方案，放到 Assets/Art/Characters/Portraits
```

### 默认提供点击预览

```text
/ekko-image-gen:generate 生成一张像素风红色治疗药水图标，透明背景
```

主代理完成 `Read` 检查、验收和必要重试后，会返回绝对文件路径和一个普通 `http://127.0.0.1` 链接。用户可在 Claude Code 终端中 Ctrl/Cmd+点击该链接，由浏览器显示图片；插件不会主动弹出浏览器、图片查看器或编辑器。

链接默认 15 分钟后失效，文件本身不会删除。过期后说“重新给我刚才图片的预览链接”即可复用已验收路径，不会重新生成。一次最多为 4 张验收图创建链接。

### 自主批量素材

```text
/ekko-image-gen:generate 根据当前游戏任务规划并生成所需的角色头像、技能图标和背包物品图标；并行生成，完成后检查风格一致性，不合格的单项再重试
```

主代理负责素材清单、目录、共享美术方向和最终验收。worker 只执行分配到的单个或小批 job。

## 输出行为

成功后应先使用 Claude Code 的 `Read` 读取图片，以便支持视觉渲染的宿主直接展示。最终结果至少包含：

```markdown
- 文件：`D:\project\game\Assets\UI\health-potion.png`
- [打开图片](http://127.0.0.1:43210/random-token/1/health-potion.png)（15 分钟内有效）
- 服务 URL：http://localhost:3050/images/...png
```

本地 `file://` 链接仍作为兼容信息保留，但不是主要动作。主代理在最终验收后调用 `scripts/preview-image.mjs`，为最多 4 张图片生成带随机 token 的 loopback HTTP URL。普通 HTTP 链接更容易被 Claude Code 和终端识别为可 Ctrl/Cmd+点击的目标。

预览服务只绑定 `127.0.0.1`，只提供请求中的具体图片，不开放目录，并发送 `no-store`、`nosniff`、CSP 与 no-referrer 响应头。15 分钟后进程自动退出。它不会执行浏览器或系统 opener，因此不会主动弹出任何应用。

状态 `ready` 只表示临时链接已经可用。SSH、容器或远程开发中，浏览器所在主机可能无法访问 Claude Code 主机的 loopback 地址；此时仍使用绝对路径。预览链接失败不会把已经成功的图片生成改成 `partial` 或 `error`。

runner 使用排他写入，不覆盖已有文件；发生同名冲突时自动添加数字后缀。多图 job 还会报告 `requestedCount`、`returnedCount`、`requestCount`、`countSplitUsed` 和 `usageByRequest`。上游短返回会保留已有文件并产生数量告警；后续拆分请求失败，或同一响应中较后的图片解码、下载或写入失败时，job 状态为 `partial`，所有已经成功落盘的图片都会保留并返回本地路径与 host-dependent 便利链接。

## 输出目录策略

优先级：

1. 用户显式目录；
2. 当前任务已经确定的目标；
3. `CLAUDE.md` / `AGENTS.md` 与项目资源规则；
4. 消费该图片的现有模块及邻近资源；
5. 项目已有的常规素材目录；
6. `<项目根>/generated-images/` 回退目录。

目录推断由当前主代理完成。worker 接收明确路径后不得自行改变全局放置策略。

## 隐私与副作用

- 请求会把提示词和选择的参考图片发送到用户配置的服务；第三方 HTTPS endpoint 会在其服务器上处理这些内容。
- 远程图片 URL 会先由 Claude Code 所在主机下载，再作为文件上传。
- 生成文件写入主代理选择的项目目录。
- 用户发起生成或编辑后，主代理默认在最终验收后启动一个 15 分钟的 loopback-only 预览服务并返回链接；不会主动打开任何 GUI。worker 与后台执行只返回路径。
- API Key 只由 runner 从本地配置或环境变量读取。
- runner 不删除失败或被主代理拒绝的图片。
- 插件没有 hook、MCP 常驻进程或自动后台任务。

## 测试

```bash
node --check plugins/ekko-image-gen/scripts/image-gen.mjs
node --check plugins/ekko-image-gen/scripts/preview-image.mjs
node --test plugins/ekko-image-gen/tests/*.mjs
python -m json.tool plugins/ekko-image-gen/.claude-plugin/plugin.json >/dev/null
claude plugin validate plugins/ekko-image-gen --strict
```

测试使用隔离的本地 HTTP server 和 mock detached child，不接触真实 API Key、真实图片服务、用户配置或远程仓库，也不会启动浏览器、图片查看器或编辑器。

## 安装

### 从 GitHub marketplace 安装

在 Claude Code 中执行：

```text
/plugin marketplace add ZaunEkko/claude-plugins
/plugin install ekko-image-gen@zaunekko
/reload-plugins
```

或使用 CLI 明确指定 user scope：

```bash
claude plugin marketplace add ZaunEkko/claude-plugins
claude plugin marketplace update zaunekko
claude plugin install ekko-image-gen@zaunekko --scope user
```

### 从本地 clone 安装

```bash
claude plugin marketplace add --scope user "<path-to-cloned-claude-plugins>"
claude plugin install ekko-image-gen@zaunekko --scope user
```

安装后创建 `~/.claude/ekko-image-gen.local.json`，普通用户只需填写 `baseUrl` 和 `apiKey`。不要把真实 API Key 粘贴进 Agent 对话；应直接在用户目录的配置文件中填写。安装或更新后，在当前 Claude Code 会话执行 `/reload-plugins`。

## 许可证

MIT。参见仓库根目录 `LICENSE`。
