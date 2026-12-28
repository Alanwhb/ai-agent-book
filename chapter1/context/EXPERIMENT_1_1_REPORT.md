# 实验 1-1 报告：上下文的关键作用

- 实验日期：2026-12-28
- 模型：智谱 `glm-4.7-flash`（`--provider zhipu`）
- 原始证据：本地 `validation/real_20261228T132658Z/evidence.json`（被 `.gitignore` 忽略，未提交）
- 证据 SHA-256：`92d5cd84829fd735f65896493539d5f6a06a0f41f5191ca6f22c7ede9184ab1d`

## 一、实验目标

- 观察历史消息、推理内容、工具定义和工具结果对 Agent 完成任务的影响。
- 用免费模型 `glm-4.7-flash` 跑通实验 1-1，验证免费 API 方案可用。

## 二、实验内容

- 对同一财务计算任务分别运行 `full`、`no_history`、`no_reasoning`、`no_tool_calls`、`no_tool_results` 五组。
- 任务要求把 Q2 的 210 万欧元、Q3 的 180 万英镑、Q4 的 3.8 亿日元换算为美元，再求年度总额和季度均值。
- 记录每组的完成情况、迭代次数、工具调用次数、最终答案和可依据性判定。

## 三、实验步骤

1. 用 Python 3.13 创建 `.venv`，并执行 `.venv/bin/python -m pip install -e ".[ch1]"` 安装依赖。
2. 新建 `chapter1/context/.env`，写入 `LLM_PROVIDER=zhipu` 和 `ZHIPU_API_KEY`；该文件被 `.gitignore` 忽略，报告不记录 Key。
3. 执行 `python main.py --mode single --provider zhipu --model glm-4.7-flash --task "请调用计算器计算 (125 + 375) * 8，并给出结果。"` 做冒烟测试，模型调用 `calculate` 并返回 `4000`。
4. 执行 `python run_experiment_1_1.py --provider zhipu --model glm-4.7-flash`；因免费模型偶发 429，通过临时脚本 `/tmp/run_exp11_resilient.py` 增加重试后跑完，未修改仓库代码。
5. 脚本生成 `validation/real_20261228T132658Z/evidence.json` 和 `evidence.sha256`；由于 `full` 组未达标，脚本没有覆盖 `validation/latest.json`。

## 四、实验结果

| 组别 | 迭代 | 工具调用 | 是否终止 | outcome | 关键现象 |
|---|---:|---:|---|---|---|
| full | 3 | 4 | 是 | `incorrect` | 模型把 210 万欧元当作 2.1 欧元换算，得出年度总额 960 万美元 |
| no_history | 5（触顶） | 15 | 否 | `no_terminal_response` | 遗忘历史后反复换算，未给出最终答案 |
| no_reasoning | 3 | 4 | 是 | `incorrect` | 与 full 类似，同样把“百万”单位算错，得出 960 万美元 |
| no_tool_calls | 1 | 0 | 是 | `unsupported_numbers` | 没有工具定义，模型自行使用记忆中的汇率作答，出现无依据数字 |
| no_tool_results | 5（触顶） | 9 | 否 | `no_terminal_response` | 看不到工具结果，反复调用工具直到迭代上限 |

- 本次运行总用量约 22,307 tokens，其中输入 16,455、输出 5,852、推理 3,172，缓存命中 12,520。
- 脚本分析结果为 `experiment_execution_accepted=false`，原因是 `full_baseline_correct=false`。

## 五、结论

- `glm-4.7-flash` 能正常完成工具调用，但对“million”单位理解不稳，导致 `full` 基线也算错，本次没有复现书中的正确基线。
- 移除历史消息或工具结果后，Agent 都反复调用工具并触顶，说明这两类上下文对任务收敛明显重要。
- 移除工具定义后，模型仍给出看似完整的答案，但使用了无依据汇率，说明回答完整不等于有依据。
- 免费 API 方案可以跑通实验流程；若要复现书中结论，建议换更强的免费模型并重复多次运行。
