# `ekko-image-gen` 使用指南

`ekko-image-gen` 通过一个 Claude Code 命令调用用户配置的 OpenAI-compatible Images API。endpoint 可以是 localhost，也可以是第三方 HTTPS 服务；当前 Agent 负责根据项目上下文决定素材目录、展示结果、验收图片和定向重试，并默认返回可 Ctrl/Cmd+点击的临时 loopback HTTP 预览链接。

## 命令

```text
/ekko-image-gen:generate <图片需求>
```

同一个命令自动识别：

- 没有参考图：文生图；
- 当前消息粘贴或附加了图片：图生图；
- 提供多个图片路径或 URL：多参考图编辑；
- 多个独立素材：受控 worker 并行生成；
- 需要更高细节或更精确编辑的素材：主代理把该 job 单独升到质量档模型，同批其余素材仍走速度档；
- 一张图的多个方案：使用一个逻辑 job 的 `count: 1-4`，runner 可按服务商单次上限自动拆分；
- 用户发起生成或编辑：主代理验收后默认返回绝对路径和临时 `http://127.0.0.1` 点击预览链接；
- 用户 Ctrl/Cmd+点击链接：浏览器显示图片，插件本身不会主动弹出应用；
- 链接过期后要求重新预览：复用已验收本地路径，不重新生成。

## 快速配置

创建 `%USERPROFILE%\.claude\ekko-image-gen.local.json`：

```json
{
  "baseUrl": "https://your-openai-compatible-service.example/v1",
  "apiKey": "replace-with-local-key"
}
```

密钥文件位于用户目录，不进入插件仓库。普通用户只需填写 `baseUrl` 和 `apiKey`；模型不写死在插件里：首次填完 `baseUrl` 和 `apiKey` 后运行 `/ekko-image-gen:models`，它会列出该服务实际提供的模型、和你一起定下优先顺序并写回配置。多图能力由真实响应自动适配。修改配置后下一次调用立即生效。

`maxImagesPerRequest` 是高级可选上限，默认 `4`，有效范围 `1-4`。不配置时，如果服务对 `n: 3` 只返回一张，runner 会从真实响应推断有效单次能力，并在原始逻辑 `count` 范围内安排有界 follow-up 请求。如果服务直接以 `400` 拒绝 `n` 参数本身（常见于把 Images API 转译成 Responses API `image_generation` 工具的网关），runner 会改用单图重发并把本次运行的后续请求都限制为每次一张，仅记录警告而不让 job 失败。不同素材 job 仍可并发执行。

`maxOutputBytes` 是高级可选的单张输出上限，默认 50 MiB。除了限制解码后的 base64 图片和流式图片 URL，runner 还会在解析前限制 Images API JSON：按本次请求数量和 base64 膨胀推导容量，并预留 64 KiB 元数据；超限返回 `response_too_large`，不会重试或切换模型。

如果由 Agent 协助安装，应让 Agent 检查并创建只包含 `baseUrl` 与占位 `apiKey` 的配置模板，然后提示用户直接编辑 `%USERPROFILE%\.claude\ekko-image-gen.local.json`（Windows）或 `~/.claude/ekko-image-gen.local.json`。不要在对话中粘贴 API Key。使用第三方 endpoint 时，提示词和参考图会发送到该第三方服务。

**插件代码里没有任何模型名。** 解析顺序是:用户配置的 `models` → 该 endpoint 上次成功用过的模型 → 服务目录里自己声明为图像能力的模型(按 `created` 取新)。都拿不到时报 `model_unresolved` 并附上完整目录，不做猜测。

所以推荐的用法是:填完 url 和 key 后运行一次 `/ekko-image-gen:models`，它会列出该服务实际有什么、建议一条优先顺序、经你确认后写进配置。**换了服务商就再运行一次**，它会指出旧链里哪些模型在新目录中已不存在，并重新定链。

服务商若提供速度档和质量档，批量素材默认走链首，Agent 会按 job 单独把主视觉、高细节大图、以及需要严格保留参考图特征的编辑升到质量档，不会整批升档；视觉复核不过且属于画质问题时也会对该 job 升档重试。OpenAI-compatible 描述的是 HTTP API 形状；只有目标 endpoint 使用其他模型名或需要自定义 fallback 时，才配置有序 `models` 列表。runner 会在上游、限流或模型可用性错误后自动尝试下一模型，用户要求严格固定模型时可设置 `strictModel: true`。同一次运行中，第一个成功命中的模型会被记住，后续 job 直接从该模型开始，不会每个 job 都重复一次失败探测；显式指定了 `model` 的 job 保持自己的优先顺序，升档不受影响。

支持 `1:1`、`2:3`、`3:2`、`3:4`、`4:3`、`9:16`、`16:9` 及相应的 `1k / 2k / 4k` 服务预设，也可传精确 `WIDTHxHEIGHT`。服务可能接受 4K 请求但返回较小的实际像素，部分网关甚至完全忽略 `size`（连方向都由服务决定），最终结果会同时报告请求尺寸和实际尺寸。

`quality` 可用 `auto / low / medium / high / xhigh / max`。`xhigh` 与 `max` 由 GPT Image 2.5 引入，早于 2.5 的服务会直接拒绝这两个值。

画质由 Agent 按每张图决定，就像选模型档位一样：交付给你的素材默认用 `high`，只有明确是草稿或试风格时才降低。你也可以随时在会话里直接说，例如「这批都用 high」或「先出草稿就行」，Agent 会照此执行，直到你改口。要求最高画质时，Agent 只会在当前模型支持的情况下使用 `xhigh` / `max`；服务拒绝时退回 `high`，并告诉你实际用了哪一档。

各家服务商支持的额外参数都不一样，有的还没有 GPT Image 2.6 模型，所以插件不内置任何一家的私有参数。除非你的要求明确对应某个标准参数（见下方“透明背景、格式与保真”），默认不发送任何额外字段，由服务商使用自己的默认值；以 GPT Image 2.6 为例，`complexity` 默认就是 `high`，即最高的规划程度。插件不会主动降低任何与画质有关的参数。

确实想对某张图做取舍时，只写在那个 job 上：

```json
{ "id": "draft-sketch", "prompt": "...", "extraParams": { "complexity": "low" } }
```

只有该服务**每个请求都必须带**的字段才适合写进配置文件的 `extraParams`。`complexity` 这类画质与速度的取舍不要写进配置，否则之后所有图片都会被固定在这个档位。`model`、`prompt`、`n`、`size`、`quality` 等由插件自己管理的字段不能通过它覆盖。结果里的 `format` 反映实际收到的格式，文件扩展名也按实际字节决定。

## 透明背景、格式与保真

直接用自然语言说就行，agent 会只在相关的图上加对应参数：

| 你说 | 发送的参数 |
|---|---|
| 要透明背景、抠图、无底贴纸 | `background: "transparent"`，格式用 PNG（要 WebP 时用 WebP） |
| 要 WebP / JPEG | `output_format: "webp"` / `"jpeg"` |
| 压缩到某个程度、文件小一点 | `output_compression`（0–100，只对 WebP / JPEG 生效） |
| 改图时人脸、标志、细节别变 | `input_fidelity: "high"` |

JPEG 不支持透明，两样都要时 agent 会说明并改用 PNG 或 WebP。服务商可能照做、忽略或拒绝这些参数，所以结果会报告按实际字节判断的 `format` 和 `hasAlpha`：`hasAlpha` 为 `false` 就一定不是透明图，哪怕画面上画着棋盘格。格式或透明背景被拒绝时，agent 会告诉你，由你决定下一步。

## 局部重绘

改图时可以给一张蒙版，只修改指定区域：

```json
{ "id": "new-sky", "prompt": "把天空换成黄昏", "images": "photo.png", "mask": "sky-mask.png" }
```

蒙版是带透明通道的 PNG，尺寸与第一张参考图完全一致，**透明的部分会被修改**，不透明的部分保留。黑白图不能直接当蒙版。你也可以只描述区域，例如“只改右上角的招牌”，agent 会用本机已有的工具做一张蒙版，并告诉你它覆盖了哪里。蒙版不合规时插件在本地直接报错，不会发出请求。模型把蒙版当作引导，区域外仍可能有细微变化，agent 会对照原图说明。

## GIF 动图

直接说“做成 GIF / 动图”即可，agent 会只在那一张图上加 `"extraParams": { "output_format": "gif" }`。能不能拿到动图取决于服务商：有的返回循环播放的多帧 GIF，有的直接拒绝，有的悄悄退回静态 PNG。agent 会检查结果的 `format`，不是 `image/gif` 时如实告诉你，不会换格式重试，也不会拿几张静态图拼一个假动图。帧数、尺寸、节奏由服务商决定（实测的一家网关固定 9 帧、416×416、每帧 200ms、无限循环），适合加载动画、小特效、表情这类短循环，不适合需要精确逐帧的精灵图。

插件不支持 SVG：实测网关会拒绝或静默返回位图，多数服务商也没有。需要矢量图时，agent 可以直接手写简单的 SVG 代码。

## 示例

### 单张图片

```text
/ekko-image-gen:generate 生成一个适合当前产品登录页的抽象安全插画，不要文字
```

### 直接粘贴图片

粘贴图片并在同一条消息中输入：

```text
/ekko-image-gen:generate 保留人物和构图，把整体改成低多边形游戏立绘风格
```

### 默认提供点击预览

```text
/ekko-image-gen:generate 生成一张适合当前产品登录页的抽象安全插画，不要文字
```

主代理完成 `Read` 检查、验收和必要重试后，会返回绝对路径和一个 15 分钟有效的 `http://127.0.0.1` 链接。用户可在 Claude Code 终端中 Ctrl/Cmd+点击链接，由浏览器显示图片；插件不会主动启动浏览器、图片查看器或编辑器。链接过期后可要求重新生成预览链接，图片不会重新生成。一次最多为 4 张验收图创建链接。

### 项目素材

```text
/ekko-image-gen:generate 为当前 Godot 游戏生成治疗药水、法力药水和钥匙三枚背包图标；由你判断现有素材目录，并检查三张图的风格一致性
```

主代理先读取项目上下文和素材结构，再把明确的 job 分给最多 4 个一层叶子 worker。worker 没有 `Agent` 工具，不能继续递归派生。

## 结果

成功结果会：

1. 使用 `Read` 尝试在 Claude Code 中直接显示图片；
2. 输出作为持久结果的绝对文件路径；
3. 输出 `[打开图片](http://127.0.0.1:...)` 临时预览链接；
4. 输出服务返回的 HTTP URL；
5. 报告 `requestedCount`、`returnedCount`、请求拆分状态和每次请求的原始 usage；
6. 保留上游短返回或后续请求失败前已经生成的文件，并明确标注数量告警或 `partial` 状态；
7. 标明主代理验收结果和是否发生重试；
8. 标明预览链接 15 分钟有效；预览 helper 失败时仍保留成功生成状态和绝对路径。

本地 `file://` 链接仍可能受 Claude Code 渲染器和终端宿主限制，因此不再作为主要点击入口。主代理在最终验收后调用 `preview-image.mjs`，启动只绑定 `127.0.0.1` 的临时服务，为最多 4 张具体图片生成带随机 token 的普通 HTTP 链接。

helper 不执行系统 opener，也不启动浏览器、图片查看器或编辑器。用户是否打开由 Ctrl/Cmd+点击决定。服务不开放目录，发送 `no-store`、`nosniff`、CSP 与 no-referrer 响应头，并在 15 分钟后退出。SSH、容器或远程开发可能使浏览器无法访问 Claude Code 主机的 loopback 地址，此时使用绝对路径。

## 输出目录

用户指定路径时严格使用该路径。未指定时，当前 Agent 综合任务上下文、`CLAUDE.md` / `AGENTS.md`、项目类型、现有资源目录和消费代码选择位置。无法可靠判断时回退到项目根目录的 `generated-images/`。

## 安装

在 Claude Code 当前会话中：

```text
/plugin marketplace add ZaunEkko/claude-plugins
/plugin install ekko-image-gen@zaunekko
/reload-plugins
```

CLI user-scope 安装：

```bash
claude plugin marketplace add ZaunEkko/claude-plugins
claude plugin marketplace update zaunekko
claude plugin install ekko-image-gen@zaunekko --scope user
```

本地 clone 开发时，也可以把 marketplace source 换成仓库目录：

```bash
claude plugin marketplace add --scope user "<path-to-cloned-claude-plugins>"
claude plugin install ekko-image-gen@zaunekko --scope user
```

安装完成后，按“快速配置”一节创建用户配置文件，再执行 `/reload-plugins`。

## 故障排查

- `missing_api_key`：检查用户级 JSON 或 `EKKO_IMAGE_GEN_API_KEY`。
- 连接失败：确认用户配置中的 `baseUrl` 可访问；localhost 服务需已启动，第三方 HTTPS endpoint 需检查网络、URL 和认证。
- 图生图 URL 失败：优先粘贴图片或使用本地路径；runner 会从宿主下载后 multipart 上传。
- `queue_timeout`：降低 worker 数量或检查是否存在长期占用的生成请求。
- `response_too_large`：Images API 返回的 JSON 超过按单图上限和本次请求数量推导出的安全边界；检查服务异常响应，或在确认输出确有需要后提高 `maxOutputBytes`。
- 请求多张但服务单次只返回一张：runner 会自动补齐；若后续请求失败，检查 `partial` 错误。已知服务只能单张时可选设 `maxImagesPerRequest: 1` 以省去首次探测。
- `unknown_parameter` 且消息指向 `n`：服务不接受单次多图，常见于把 Images API 转译成 Responses API `image_generation` 工具的网关。runner 会自动改用单图重发并记录告警；若仍失败，显式设置 `maxImagesPerRequest: 1`。
- `model_not_found` 或提示模型在当前分组不可用：确认该 API Key 所属分组已开通图像模型。runner 会沿配置链尝试下一个模型，全部失败才报错，错误详情中的 `modelAttempts` 会列出每个模型的实际状态。
- `quality must be auto, low, medium, high, xhigh, or max`：传入了不支持的画质值；`xhigh` 与 `max` 需要服务端支持 GPT Image 2.5。
- `mask has no alpha channel` / `mask is ...; they must match`：蒙版没有透明通道，或尺寸与第一张参考图不同。重新导出带透明区域、同尺寸的 PNG。
- 加了 `extraParams` 之后请求报错：该服务不认识这个字段。把它从配置里删掉即可；插件不会替你判断哪家支持哪个参数。
- 点击预览链接无响应：确认终端允许 Ctrl/Cmd+点击普通 HTTP URL，并检查链接是否已超过 15 分钟；过期后可要求重新创建预览链接。
- `preview_start_failed`：临时 loopback 服务未能启动；图片仍已成功生成，请使用绝对路径。
- SSH / 容器 / 远程开发：`127.0.0.1` 可能指向 Claude Code 所在主机而不是浏览器所在主机；使用端口转发或绝对路径。
