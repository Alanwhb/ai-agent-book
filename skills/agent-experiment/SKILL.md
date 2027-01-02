---
name: agent-experiment
description: 在 ai-agent-book 仓库中定位、运行并报告 chapterN 配套实验时使用——从 chapterN/README.md 定位实验文件夹与实验 README，统一改用智谱 glm-4.7-flash（多模型对比时配 OpenRouter 免费模型）的 API 完成模型调用，并输出精简的 EXPERIMENT_n-m_REPORT.md。用户说“做/跑/复现实验 n-m”“跑第 N 章实验”“写实验报告”时触发；不用于纯概念解释、改章节正文或与实验无关的代码开发。
---

# 项目实验执行

本 skill 让 Agent 精准找到本仓库某个实验的文档，按实验要求完成可执行部分，并用项目统一标准调用模型，最后产出精简、如实的实验报告。

## 何时使用

- 用户要求做、跑、复现本书某章某个编号实验（如“实验 1-1”“跑第 3 章实验 2”“复现 4-2”）。
- 用户要求根据 `chapterN/README.md` 做实验并写实验报告。
- 不用于：仅解释书中概念、修改章节正文、与实验无关的功能开发。

## 核心原则

1. **先定位，后动手。** 实验入口是 `chapterN/README.md`，具体指导是实验文件夹下的 `README.md`。不要凭实验编号猜文件夹名。
2. **模型调用只用标准方式。** 所有需要调用模型的实验，统一使用智谱 `glm-4.7-flash`（见 `docs/MODEL_API_GUIDE.md`），**不要照搬实验 README 里指定的 provider、模型或调用方式**。多模型对比时第二模型用 OpenRouter 免费模型。
3. **如实报告，不凑结论。** 报告必须写真实运行结果、失败、跳过与简化；不要求与 README 预期一致，也不能为了复现书中结论而修改数据或措辞。报告精简，只写现象与本质，不写命令/输出流水账。
4. **不确定先问用户。** 实验开始前，凡有不确定项（范围、资源、Key、是否接受简化、是否改代码等）先向用户确认，不要擅自猜测或硬跑。
5. **达到基础目的即可。** 资源或实现难度过高时，可以只完成简单、基础的部分，但必须如实说明缩减了什么。

## 第一步：精准定位实验文档

输入实验编号 `n-m`（`n` 为章号，`m` 为该章实验序号）：

1. 打开 `chapterN/README.md`。
2. 在“配套项目”表格中找以 `n-m` 开头的行，取出实验文件夹链接。表格可能有多行合并或跨章，例如：
   - `| 1-1 | [context](context/) |` → 文件夹 `chapter1/context/`
   - `| 3-1, 3-2 | [user-memory](user-memory/) |` → 同一文件夹对应多个实验编号
   - `chapter8/README.md` 中 `| 8-1, 8-2 | [learning-from-experience](../chapter1/learning-from-experience/) |` → 跨章引用 `chapter1/learning-from-experience/`
   - 同一编号也可能出现在多行（如外部仓库 `📖` 或不同实现），需逐一列出。
3. 进入该实验文件夹，打开它的 `README.md`；这是本实验的具体指导文档。若不存在，查看目录内其他说明/代码，并在最终报告中说明。
4. 如果该编号没有可运行文件夹（标注“正文实验”“🚧”等，如 2-7、9-4），或同一编号对应多个候选目录/外部仓库，**不要猜**：列出候选并询问用户要做哪一个。
5. 可选参考 `chapterN/EXPERIMENT_LEDGER.md`、`docs/EXPERIMENT_STATUS.md` 了解实验要求与已有证据；它们不是运行指导。

## 第二步：开始前先确认不确定项

在正式运行前，只要存在以下任一不确定，就先向用户提问：

- 实验编号、目标文件夹、要跑的子实验或参数不明确；
- 缺少运行资源：`ZHIPU_API_KEY` / `OPENROUTER_API_KEY`、其他服务凭据、GPU、模型权重、外部仓库、数据集或网络访问；
- README 要求多个模型、多次重复或大规模运行，是否需要缩减（如对比模型减到 2 个、重复次数减少、只跑基础部分）；
- 需要修改仓库代码、下载大文件、访问付费/外部服务，或耗时/额度可能较大；
- `glm-4.7-flash` 可能不具备实验要求的模态/工具能力（图片生成、语音、托管搜索、嵌入等），需要确认替代方案或简化范围；
- 输出位置或报告命名有歧义。

若用户已经给出明确指令，或不确定项不影响实验基础目的，可按“最小可行基础实验”推进，并在报告中写明所做的简化。

## 第三步：用 glm-4.7-flash 标准方式调用模型

先读 `docs/MODEL_API_GUIDE.md`，按其中的方式实现。核心要点：

- 主模型固定：`provider=zhipu`、`model=glm-4.7-flash`、`base_url=https://open.bigmodel.cn/api/paas/v4`、Key 变量 `ZHIPU_API_KEY`。
- **共享注册表中 `zhipu` 的默认模型是 `glm-5.2`，不是 `glm-4.7-flash`**。因此必须显式指定模型：
  - 实验支持 CLI：`python main.py --provider zhipu --model glm-4.7-flash ...`
  - 实验读环境变量：`LLM_PROVIDER=zhipu`，再按该实验配置设置 `MODEL_NAME=glm-4.7-flash` 或 `LLM_MODEL=glm-4.7-flash`（先读该实验的 `config.py`/README 确认变量名）。
- 代码调用优先通过共享注册表：

```python
from openai import OpenAI
from agentbook.providers import resolve_backend

backend = resolve_backend("zhipu", model="glm-4.7-flash")
assert backend.provider == "zhipu" and backend.model == "glm-4.7-flash"
assert not backend.using_openrouter  # 防止缺 Key 时静默回退到 OpenRouter
client = OpenAI(api_key=backend.api_key, base_url=backend.base_url)
```

- 多模型对比：主模型 `glm-4.7-flash`，第二模型用 OpenRouter 免费模型，默认 `--provider openrouter --model nvidia/nemotron-3.5-lightning:free`（Key：`OPENROUTER_API_KEY`；`google/gemma-4-31b-it:free` 等免费模型也可用，但共享池可能 429）。**对比保留 2 个模型即可**，不必凑齐 README 里的全部模型。
- 若实验代码写死其他 provider/model，做**最小适配**：优先通过参数/环境变量切换；必要时加一个临时脚本或小改动，用 `resolve_backend` 或 OpenAI 兼容客户端直接调用 `glm-4.7-flash`。改动文件与临时脚本在报告中说明。
- 若实验不需要调用模型（纯离线/确定性/本地计算），按文档直接运行，不要调用模型。
- 免费模型可能 429/超时：实测 `glm-4.7-flash` 常返回 429（code 1305「当前访问量过大」），约 30 秒内退避重试到第 4 次成功；做有限次带等待的重试（如 5 次，间隔 5/10/15/20 秒），仍失败就如实记录。不要把 API Key 或原始敏感响应写入报告、日志或提交。
- 推理模型会输出 `reasoning_content`，推理 token 计入 `max_tokens`；`max_tokens` 太小（如实测 64）会只消耗推理 token 而 `content` 为空。实验建议 `max_tokens` 至少 1024（常用 8192）。

## 第四步：执行实验

0. **统计窗口起点**：需求范围确认完成、准备执行实验步骤时，才算本次实验“正式开始”。此前定位文档、理解需求、向用户提问与方案讨论的消耗不计入本实验；同一会话里其他实验的消耗也不计入。若客户端能看到会话累计用量，在正式开始处记下基线快照；若无法切分用量，按第五步如实说明，不要把整段会话用量算进来。
1. 按实验 `README.md` 找到最简可运行入口和最小依赖；优先离线/无 Key 可跑的部分。
2. 环境安装遵循实验 README 或项目约定（优先 `python -m pip install -e ".[chN]"`，或该实验的最小依赖集合）。不要改动与实验无关的文件。
3. 资源不足或实现过于复杂时，允许缩减到基础实验：减少模型数量（对比至少保留 2 个）、减少样本/重复次数、跳过依赖外部服务或硬件的子项。只要能达到实验的基础教学目的即可。
4. 运行中记录关键设置（模型、样本数、简化点、失败原因），同时累计每次模型 API 响应的 `usage`（`prompt_tokens` / `completion_tokens` / `total_tokens`，有 `reasoning_tokens`、`cached_tokens` 时一并记录），按 provider/model 汇总；不要在最后凭印象估算。不要把每条命令和完整输出流水账搬进报告。
5. 如果实验文档预期结果与 `glm-4.7-flash` 实际表现不一致，如实记录偏差，不强行凑结果。

## 第五步：输出实验报告

- 位置：实验文件夹根目录（与实验 `README.md` 同级）。
- 文件名：`EXPERIMENT_n-m_REPORT.md`，其中 `n-m` 为实验编号，如 `EXPERIMENT_1-2_REPORT.md`。（仓库已有的 `chapter1/context/EXPERIMENT_1_1_REPORT.md` 是历史文件，使用下划线；新报告按此连字符格式。）
- 要求精简：每一部分几句话讲清现象与本质，全文尽量控制在一屏左右；不写操作/输出流水账，不贴大段日志、完整代码或原始 API 回执。
- 固定结构：

```markdown
# 实验 n-m 报告：<实验名>

- 日期：YYYY-MM-DD
- 模型：智谱 glm-4.7-flash（provider=zhipu）
- 简化说明（如有）：

## 目标

## 问题

## 步骤

## 结果及结果分析

## 结论

## 实验开销（Token）

- 统计窗口：<正式开始时间/事件> → <报告完成时间>
- 执行开销（Agent 自身）：
- 实验内第三方 API 调用开销：
  - 调用次数：
  - 按模型/供应商汇总：
```

各部分写法：

- **目标**：一句话说明这个实验要验证/观察什么。
- **问题**：本实验要回答的具体问题或假设。
- **步骤**：最小必要步骤和关键设置（模型、样本数、简化/改动），不逐条抄命令。
- **结果及结果分析**：关键数据或现象 + 解释；可以用小表格；失败、偏差、未完成都写清楚。
- **结论**：能否支持假设、与书中预期的差异、局限与后续建议。
- **实验开销（Token）**：放在报告最后的附带信息，保持简短，不展开流水账：
  - **统计窗口**：从本次实验的**需求确认完成、正式开始执行实验步骤**（安装依赖、准备数据、编写/适配并运行实验代码）起，到本次实验报告写成为止。实验前的定位文档、需求讨论、向用户提问确认、实验前冒烟测试等消耗**不计入**；同一会话中之前或之后其他实验的消耗也不计入。
  - **执行开销（Agent 自身）**：统计窗口内编排 Agent 自身消耗的 token（推理、写代码/脚本、运行与写报告等）。若客户端提供会话累计用量，用窗口结束值减去正式开始时记录的基线；若客户端只能给出无法切分的会话总计或完全无法获取，如实写“无法按本次实验窗口单独统计”，不得把整段会话或前一个实验的用量计入，也不得估算或编造。
  - **实验内第三方 API 调用开销**：统计窗口内实验代码调用第三方模型 API（如智谱 `glm-4.7-flash`、OpenRouter 对照模型）消耗的 token 总量。必须来自窗口内每次 API 响应 `usage` 字段的实际累计，按 provider/model 列出调用次数与 prompt/completion/total（有 reasoning/cached token 时注明）；实验前冒烟调用不计入，窗口内未调用模型则写 0。

## 常见陷阱

- 用编号直接拼文件夹名，而不查 `chapterN/README.md` 的表格链接。
- 只传 `--provider zhipu` 不传 `--model glm-4.7-flash`，实际调用了 `glm-5.2`。
- 照搬实验 README 的 provider/model（如 kimi、dashscope）或要求配置不存在的 Key。
- 缺 `ZHIPU_API_KEY` 时被 `resolve_backend` 静默回退到 OpenRouter，报告里仍写成 `glm-4.7-flash` 的结果。
- 多模型对比硬凑 README 的全部模型导致跑不完；其实保留 2 个模型即可。
- 报告写成命令和输出流水账，或隐瞒失败/简化；或为了得到书中结论而修改结果。
- 报告末尾不写 token 开销，或凭估算/编造 token 数，未按 API 响应 `usage` 实际汇总。
- 同一会话连续做多个实验时，把整段会话或前一个实验的 token 计入本次报告；或把实验前的需求确认/讨论 token 计入实验开销。
- 实验开始前不确认资源与范围，跑到一半失败才报告。

## 配套文档

- `docs/MODEL_API_GUIDE.md` — 模型 API 调用标准方式（实验前先读）
- `chapterN/README.md` — 本章实验索引与编号到文件夹的映射
- `chapterN/<实验文件夹>/README.md` — 具体实验指导
- `chapterN/EXPERIMENT_LEDGER.md`、`docs/EXPERIMENT_STATUS.md` — 实验要求与证据状态（参考）
