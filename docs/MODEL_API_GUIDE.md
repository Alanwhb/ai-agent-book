# 实验模型 API 调用规范

本文是 `ai-agent-book` 所有章节实验调用模型 API 的统一标准。实验代码可以各不相同，但只要实验需要调用模型，就走本文这一条路径：**智谱 `glm-4.7-flash`（OpenAI 兼容接口）**。不要照搬各实验 README 里指定的其他厂商、模型或调用方式。

## 1. 默认配置

| 项目 | 值 |
| --- | --- |
| provider | `zhipu` |
| model | `glm-4.7-flash` |
| base_url | `https://open.bigmodel.cn/api/paas/v4` |
| API Key 环境变量 | `ZHIPU_API_KEY` |
| 费用 | 智谱开放平台免费调用（以[官方模型页](https://docs.bigmodel.cn/cn/guide/models/free/glm-4.7-flash)为准） |

- 免费模型可能遇到 `429` 限流或偶发超时。实测智谱 `glm-4.7-flash` 多次返回 `429`（错误码 `1305`「该模型当前访问量过大」），约 30 秒内退避重试到第 4 次才成功。调用方应做**有限次**带等待的退避重试（如 5 次，间隔 5/10/15/20 秒），仍失败就如实记录，不要无限重试。
- 需要多模型对比或 `glm-4.7-flash` 不可用时，第二模型统一使用 OpenRouter 免费模型；项目已原生支持：

| 项目 | 值 |
| --- | --- |
| provider | `openrouter` |
| model | `nvidia/nemotron-3.5-lightning:free`（也可以是其他带 `:free` 且支持工具调用的模型） |
| base_url | `https://openrouter.ai/api/v1` |
| API Key 环境变量 | `OPENROUTER_API_KEY` |

> OpenRouter 的免费模型共享上游池，容易临时 `429`。实测 `google/gemma-4-31b-it:free` 当时持续被上游限流，而 `nvidia/nemotron-3.5-lightning:free` 可正常调用并支持工具调用，因此默认用它；如遇限流可换其他带 `:free` 且支持 `tools` 的模型。

## 2. 配置方式

推荐把 `.env` 集中放在**仓库根目录**（`.gitignore` 的 `.*` 规则会忽略它，不要提交到 Git）。各实验的仓库内 `config.py` 通常用 `python-dotenv` 从模块所在目录向上查找 `.env`，因此根目录 `.env` 能被大多数实验直接读到；如果实验 README 明确要求放在实验目录，也可以放在实验目录。

```dotenv
# 主模型：智谱 GLM-4.7-Flash
# Key 申请：https://open.bigmodel.cn/ → 控制台/API Keys
ZHIPU_API_KEY=your_zhipu_api_key_here

# 可选：第二模型（多模型对比）
# Key 申请：https://openrouter.ai/keys → Create Key
OPENROUTER_API_KEY=your_openrouter_api_key_here
OPENROUTER_MODEL=nvidia/nemotron-3.5-lightning:free
```

也可以直接 `export` 同名环境变量。**任何文档、报告、提交、日志里都不要出现 Key 的值**，只写环境变量名。

## 3. 标准调用方式

### 3.1 实验已支持 `--provider` / `--model`

优先用现成 CLI 参数，并**显式指定模型**：

```bash
python main.py --provider zhipu --model glm-4.7-flash [其他参数]
```

如果实验通过环境变量读取配置（变量名以该实验的 README / `config.py` 为准），则设置：

```bash
export LLM_PROVIDER=zhipu
export MODEL_NAME=glm-4.7-flash   # 有的实验用 LLM_MODEL，先读该实验 config
export ZHIPU_API_KEY=your_zhipu_api_key_here
```

> **重要**：共享注册表 `agentbook/providers/registry.py` 中 `zhipu` 的默认模型是 `glm-5.2`。只传 `--provider zhipu` 不传 `--model` 会调用 `glm-5.2`，不是本项目实验要求的 `glm-4.7-flash`。**每次都必须显式指定 `glm-4.7-flash`。**

### 3.2 代码中调用（推荐：共享注册表）

`agentbook.providers.resolve_backend` 是整个项目统一的 provider 解析入口，所有章节共用。先确保仓库根包已安装（`python -m pip install -e ".[chN]"` 或 `pip install -e .`），或在 `PYTHONPATH` 中包含仓库根目录。

```python
from openai import OpenAI
from agentbook.providers import resolve_backend

backend = resolve_backend("zhipu", model="glm-4.7-flash")

# 实验声称使用 glm-4.7-flash 时，必须确认没有静默回退到 OpenRouter 或其他模型
assert backend.provider == "zhipu"
assert backend.model == "glm-4.7-flash"
assert not backend.using_openrouter

client = OpenAI(api_key=backend.api_key, base_url=backend.base_url)

resp = client.chat.completions.create(
    model=backend.model,
    messages=[{"role": "user", "content": "你好"}],
    temperature=0.3,
    max_tokens=8192,
)
print(resp.choices[0].message.content)
```

带工具调用时使用 OpenAI 兼容格式：

```python
resp = client.chat.completions.create(
    model=backend.model,
    messages=messages,
    tools=tools,          # OpenAI function-calling schema 列表
    tool_choice="auto",
    temperature=0.3,
    max_tokens=8192,
    timeout=180,
)
message = resp.choices[0].message
tool_calls = message.tool_calls or []
# 若模型返回推理内容，SDK 可能放在 message.reasoning_content 或 model_extra 里：
reasoning = getattr(message, "reasoning_content", None) or (
    (getattr(message, "model_extra", None) or {}).get("reasoning_content")
)
```

执行工具后，按 OpenAI 协议把 `{"role": "tool", "tool_call_id": ..., "content": ...}` 追加回 `messages`，继续下一轮。实验 1-1 已验证 `glm-4.7-flash` 支持工具调用。

**推理模型注意**：`glm-4.7-flash` 以及推荐的 OpenRouter 免费模型都会输出推理内容，推理 token 计入 `max_tokens`。实测 `max_tokens` 设为 64 或 32 时配额被推理 token 耗尽，`message.content` 为空；调到 512/1024 以上即可正常返回正文。实验建议 `max_tokens` 至少 1024（本项目实验常用 8192）。推理文本可从 `message.reasoning_content` 或 `message.model_extra["reasoning_content"]` 读取。

**关于回退**：当 `ZHIPU_API_KEY` 缺失但 `OPENROUTER_API_KEY` 存在时，`resolve_backend` 会走 OpenRouter，并把 `using_openrouter` 置为 `True`。实验要保证用的是 `glm-4.7-flash` 时，必须检查这两个字段；不要把回退后的其他模型结果写成 `glm-4.7-flash` 的结果。

### 3.3 不使用 `agentbook` 的最小直连

极少数实验或临时脚本无法导入宿主编排包时，可以直接用 OpenAI 客户端连接智谱端点（仍然是同一条标准路径）：

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["ZHIPU_API_KEY"],
    base_url="https://open.bigmodel.cn/api/paas/v4",
)
resp = client.chat.completions.create(
    model="glm-4.7-flash",
    messages=[{"role": "user", "content": "你好"}],
    temperature=0.3,
)
```

不要在没有说明的情况下改回实验 README 里的其他 provider/model；若必须直连，报告里要写明原因。

### 3.4 多模型对比

- 对比实验至少保留 **2 个模型**即可，不必凑齐 README 中列出的全部模型：
  - 主模型：`zhipu` / `glm-4.7-flash`
  - 对照模型：`openrouter` / `nvidia/nemotron-3.5-lightning:free`（或其他支持所需能力的 `:free` 模型）
- 两组使用相同的提示词、工具定义、温度和任务设置；每组记录实际 `provider`、解析后的 `model` 以及是否 `using_openrouter`。

## 4. 适配已有实验

1. 先读实验 `README.md` 和 `config.py` / `main.py`，看是否已有 `--provider`、`--model` 或 `LLM_PROVIDER`、`MODEL_NAME`、`LLM_MODEL` 等开关。
2. 能在不改代码的情况下通过 CLI 参数或环境变量切换的，优先用配置切换。
3. 实验只允许固定 provider（例如白名单只包含 `kimi`/`dashscope`）时，做最小适配：优先放开 `zhipu` 或改用 3.2 的标准调用；改动要小、可回退，并在报告中说明改了哪些文件或用了哪个临时脚本。
4. 实验依赖 `glm-4.7-flash` 不具备的能力（原生图片生成、语音、托管搜索、嵌入等）时，**先向用户说明并确认**：换用支持该能力的免费模型，或只做实验的基础部分；不要静默改用付费 API。
5. 不需要调用模型的离线实验（如确定性本地演示、数据分析、已有轨迹查看）直接按文档运行，不需要配置 Key。

## 5. 验证记录

- 2026-12-31（真实 API 实测）：
  - 智谱 `glm-4.7-flash`：普通对话成功返回 `4`，响应包含 `reasoning_content`（推理 token 125，总耗时约 1.9s）；带 `get_weather` 工具定义时成功返回 `tool_calls: get_weather`（约 2.6s）。测试期间多次出现 `429`（code `1305`「该模型当前访问量过大」），按退避策略第 4 次重试成功。
  - OpenRouter `nvidia/nemotron-3.5-lightning:free`：普通对话成功返回 `4`（约 6.7s，`cost=0`），工具调用成功返回 `get_weather`（约 2.6s，`cost=0`）。`google/gemma-4-31b-it:free` 实测被上游共享池限流（429），故默认对照模型改为 `nvidia/nemotron-3.5-lightning:free`。
  - Key 均从仓库根目录 `.env` 读取（`ZHIPU_API_KEY`、`OPENROUTER_API_KEY`），测试过程只输出 key 是否存在，不打印 key 值。
- 2026-12-30（结构验证）：`resolve_backend("zhipu", model="glm-4.7-flash")` 返回 `provider=zhipu`、`model=glm-4.7-flash`、`base_url=https://open.bigmodel.cn/api/paas/v4`、`using_openrouter=False`；从其他章节（`chapter2/context-compression`）通过 `LLM_PROVIDER=zhipu` + `MODEL_NAME=glm-4.7-flash` 也能直接解析到同一后端。
- 历史记录：`chapter1/context/EXPERIMENT_1_1_REPORT.md` 记录了 2026-12-28 使用 `--provider zhipu --model glm-4.7-flash` 完成实验 1-1 五组对照。
