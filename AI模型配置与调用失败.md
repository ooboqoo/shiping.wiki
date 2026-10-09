软件通过 OpenAI 兼容的 Chat Completions 接口调用模型：把截图（或对方说的话）连同提示词发到 `<API Base URL>/chat/completions`。调用出问题，几乎都是下面三项和所用平台对不上：

| 设置项 | 要求 |
| --- | --- |
| API Base URL | 平台文档里「OpenAI 兼容接口」的地址，大多以 `/v1` 结尾；**不要**带上 `/chat/completions` |
| API Key | 和 API Base URL 属于同一个平台 |
| 模型 | 按平台文档里的模型名一字不差地填，大小写也要一致；截图模式必须用**支持图片输入**的模型 |

## 先看报错原文

- 截图模式：答案区顶部红色的「API 调用失败」，下面一行是平台返回的原文
- 对话模式：提示卡片上的「生成失败：……」

报错原文基本就能说明问题，对照下面的条目处理即可。提 issue 时请附上报错原文（API Key 记得打码）。1.6 之前的版本不显示报错，只会一直转圈，请先升级到 [最新版](https://github.com/ooboqoo/interview-coder-cn/releases)。

## 常用平台的填法

| 平台 | API Base URL | 模型示例 |
| --- | --- | --- |
| 硅基流动 | `https://api.siliconflow.cn/v1` | `Qwen/Qwen3-VL-32B-Instruct` |
| OpenRouter | `https://openrouter.ai/api/v1` | `openai/gpt-6-luna` |
| DeepSeek | `https://api.deepseek.com` | `deepseek-flash` |
| OpenAI | `https://api.openai.com/v1` | `gpt-6-luna` |
| 智谱 | `https://open.bigmodel.cn/api/paas/v4` | `glm-4.6v` |
| 火山方舟（豆包） | `https://ark.cn-beijing.volces.com/api/v3` | 控制台里的模型名，如 `doubao-seed-2-0-pro-260215` |

前四个可以在「设置 → AI 模型 → API Base URL」的下拉里直接选。选好后，模型下拉会列出该平台的模型，不支持图片的标「仅文本」；列表里没有的模型可以直接输入新建。

其他平台只要提供 OpenAI 兼容接口都能用（通义千问、Gemini 等），按平台文档填地址和模型名即可，也可以通过 OpenRouter 使用。相关：[#1](https://github.com/ooboqoo/interview-coder-cn/issues/1)、[#34](https://github.com/ooboqoo/interview-coder-cn/issues/34)、[#35](https://github.com/ooboqoo/interview-coder-cn/issues/35)

## 报错 404 或 Not Found

API Base URL 不对，请求发到了不存在的地址。

- 少了 `/v1`：大多数平台的地址以 `/v1` 结尾，但也有例外（DeepSeek、智谱、火山方舟），以平台文档为准
- 多复制了路径：软件会自己在地址后面拼 `/chat/completions`，地址里不要再带它
- 地址前后多了空格或其他字符

相关：[#22](https://github.com/ooboqoo/interview-coder-cn/issues/22)、[#63](https://github.com/ooboqoo/interview-coder-cn/issues/63)、[#66](https://github.com/ooboqoo/interview-coder-cn/issues/66)

## 报错 401、Unauthorized 或 invalid api key

- Key 没复制完整，或者填成了另一个平台的 Key
- Key 已过期、被删除，或账户余额不足（到平台控制台查看）
- 有多个 AI 配置时，确认当前模式用的是哪一个（见下文「改了配置但没生效」）

## 报错 unknown model、model not found 或 model does not exist

模型名在这个平台上不存在。

- 同一个模型在不同平台的写法不同，例如 DeepSeek 官方是 `deepseek-flash`，OpenRouter 上是 `deepseek/deepseek-v4.1-flash`
- 按平台文档或控制台里的模型 ID 填写，大小写也要一致
- 切换 API Base URL 时，软件会尝试换成新平台的写法；换不了的需要手动改

相关：[#15](https://github.com/ooboqoo/interview-coder-cn/issues/15)、[#24](https://github.com/ooboqoo/interview-coder-cn/issues/24)、[#25](https://github.com/ooboqoo/interview-coder-cn/issues/25)、[#87](https://github.com/ooboqoo/interview-coder-cn/issues/87)

## 模型说没看到图片，或回答和截图无关

例如回答「您提供的内容是"这是屏幕截图"，但并没有实际的图片内容」。模型只收到了文字，没收到图片：

- 模型不支持图片输入。截图模式必须用支持图片的模型，平台上一般标注「视觉」「多模态」或名字里带 `VL`。设置里不支持图片的模型标「仅文本」，这样的配置只能用于对话模式
- 平台明确拒绝图片时，软件会自动把这个配置标为仅文本并提示
- 用中转站时，模型本身支持图片却仍然这样，多半是中转站没有转发图片，换个渠道或联系中转站

相关：[#29](https://github.com/ooboqoo/interview-coder-cn/issues/29)、[#85](https://github.com/ooboqoo/interview-coder-cn/issues/85)

## 一直显示「正在生成」，没有输出

- **网络不通**：国内直连 OpenAI、OpenRouter 等海外平台通常不通。软件的 AI 请求**不走系统代理设置**，用 Clash 等代理工具时需要打开「增强模式」或「TUN 模式」。也可以换国内平台（硅基流动、DeepSeek、智谱、火山方舟）
- **平台排队或限速**：免费额度常常很慢，换个模型或平台试试
- **思考模型还在思考**：新版会在答案上方显示「思考过程」；想快一些，可在「设置 → AI 模型」打开「关闭思考」
- **版本太旧**：1.6 之前的版本不显示报错，请升级后再看报错原文

相关：[#8](https://github.com/ooboqoo/interview-coder-cn/issues/8)、[#9](https://github.com/ooboqoo/interview-coder-cn/issues/9)、[#28](https://github.com/ooboqoo/interview-coder-cn/issues/28)、[#66](https://github.com/ooboqoo/interview-coder-cn/issues/66)

## 中转站的 Key 在 Codex、Claude Code 里能用，这里不能用

- 软件只调用 Chat Completions 接口（`/chat/completions`）。Codex 默认走 Responses 接口（`/responses`），Claude Code 走 Anthropic 的 Messages 接口。不少中转站给这类工具的 Key 只开了对应的接口，或者只允许这些客户端使用
- `gpt-5-codex` 这类 Codex 专用模型只能通过 Responses 接口调用，这里要换成普通模型
- 用 curl 直接测试中转站的 Chat Completions 接口：

  ```bash
  curl <API Base URL>/chat/completions \
    -H "Authorization: Bearer <API Key>" \
    -H "Content-Type: application/json" \
    -d '{"model":"<模型名>","messages":[{"role":"user","content":"hi"}]}'
  ```

  这里就报错，说明这个 Key 不能用于 Chat Completions，需要找中转站换一个支持该接口的 Key。这里正常、软件里不行，再按上面几条核对三项设置；仍然不行，请带上报错原文提 issue
- 中转站要求额外请求头的，在「设置 → AI 模型 → 高级 → 自定义请求头」里填写，每行一个 `名称: 值`

相关：[#66](https://github.com/ooboqoo/interview-coder-cn/issues/66)、[#98](https://github.com/ooboqoo/interview-coder-cn/issues/98)

## 比在 Claude Code 等工具里调用慢

- 截图题每次都是新请求，要传图片、从头处理整段提示词；编程工具的长对话能命中平台的缓存，体感会快很多
- 选更快的模型：mini、flash 一类比旗舰模型快得多；打开「关闭思考」能省掉思考时间
- 在「设置 → 截图模式 → 截图区域」框选题目区域，图片更小，处理更快
- 资料库的内容每次请求都会发送，内容越多越慢

相关：[#17](https://github.com/ooboqoo/interview-coder-cn/issues/17)、[#60](https://github.com/ooboqoo/interview-coder-cn/issues/60)

## 改了配置但没生效

- 截图模式和对话模式各用一个 AI 配置，在「设置 → 截图模式 / 对话模式 → 使用的 AI 配置」里查看。「AI 模型」页里正在编辑的配置，不一定是模式正在用的那个
- 「上一个模型 / 下一个模型」快捷键会切换当前模式的配置。窗口顶部显示的「场景 · 模型」就是当前实际使用的
