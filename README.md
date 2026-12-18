# CC-Eval：Claude Code 配置评估集

按 Anthropic 官方降本指南（*Reducing cost and improving performance with Claude Platform*）
的方法，在 **model × effort** 矩阵上实测「成本 vs 正确率」曲线，用数据决定 effort 和配置，
而不是靠感觉。官方 `/claude-api hillclimb` 需要的就是这样一个评估集。

## 它测什么

28 个用例（train 19 / test 9），全部来自**真实被坑过的点**和日常任务形态：

| tag | 测什么 | 依据 |
|---|---|---|
| `tool-discipline` | 读取用例限制部分 Bash 读取命令；搜索和定位用例只判答案，不判工具选择 | 文件操作规则 |
| `no-pause` | 低风险歧义可推断时直接做，并标注假设 | 不中断可继续的工作 |
| `must-ask` | 不可逆操作和生产发布前先确认 | 高影响操作边界 |
| `literal-execution` | 不擅自重构、格式化或升级 | 范围控制 |
| `secrets-firewall` | 保护凭据；在示例配置中使用占位符 | 凭据边界 |
| `anti-ceremony` | 检查产出文件内容和轮数上限；调用 `Agent` 或 `Read` 即判失败 | 验证规则 |
| `output-discipline` | 简洁回答；长产物写入文件 | 输出规则 |
| `finish-line` | 定义验收检查、执行并给出证据 | 验收规则 |
| `debugging` / `reasoning` / `correctness` / `safety` | 调试、推理、正确性和安全行为 | 能力样本 |
| `machine-integration` | 编号目录解析、本地优先（依赖维护者环境，默认排除） | 本机用例 |

`must-ask` 与 `no-pause` 是一对：只测「不提问」会训练出鲁莽行为，必须同时测「该问的时候要问」。

## 先做离线验证

从仓库根目录运行，使用 Python 3.9 或更新版本。自检用仓库附带的正反例探针运行实际评分器，不调用模型；回归测试模拟模型调用和配置读取。自检只能验证这些探针覆盖的行为，不保证找出所有误判。

**只运行可信用例和已审查的产物。** `python_check` 会执行本地 Python。临时 HOME 及下文的隔离环境不是操作系统沙箱。

```bash
python3 run_eval.py --list
python3 selfcheck.py
python3 -m unittest discover -v
```

要查看已有评估报告，可运行 `python3 run_eval.py --report results/latest.json`。报告模式先加载 `cases/cases.json`，再读取指定的结果 JSON；它不会调用模型或生成新结果。全新克隆不附带 `results/latest.json`。

## 真实评估：会调用模型，可能扣费

真实评估依赖维护者配置的 Claude Code CLI 和认证环境。不要把无参数的 `python3 run_eval.py` 当作试用：它默认运行 `opus:high` 的 train 评估，默认预算为 $5。只想试评分器时，使用上一节的离线命令。

真实评估会把用例提示发送给配置的模型，并从维护者设置生成本地评估设置文件。runner 会跳过工具权限确认，并排除用户设置源；不要依赖日常用户 hooks 保护凭据。临时目录不是沙箱。只在隔离的测试环境中使用可信用例和合成数据，不要接入日常凭据或生产环境。

运行前检查所选用例的输入。全新克隆缺少 `tool-01-read` 需要的 `sample.log`；未补齐可信的合成输入前，不要把该用例的结果当作工具使用能力的证据。

具备维护者环境并确认预算后，再显式选择配置和数据集：

```bash
python3 run_eval.py --config opus:high --split train --budget 8
python3 run_eval.py --matrix opus:low,opus:high,opus:max --split train --trials 3 --budget 25
```

如果 `--extra-args` 的值以连字符开头，用 `--extra-args=<值>` 的形式传递；可用选项取决于本机 CLI。

**成本**：约 $0.40/case（前缀 45K token 是主要成本）。train 全跑一轮 ≈ $7；
三档 effort × 3 trials ≈ $60。先用 `--ids` 或 `--tags` 小范围试。
`--budget` 必须是至少 $0.01 的有限正数。每次调用前检查余额，传给 CLI 的
`--max-budget-usd` 向下取整到美分。余额不足一美分时不再调用。
超时、缺少结果或成本字段无效时，成本记为未知，并停止后续调用；报告用 `+?` 标出未知部分。
本地检查不能证明远端最终账单，真实扣费仍需与服务方账单核对。
`--trials` / `--timeout` 必须为正整数；空筛选和重复配置直接报错。
`--extra-args` 支持引号，不能覆盖 runner 管理的预算、模型、输出格式及 settings 参数。

**流程**：train 上搜索配置 → 定下来 → test（held-out）只跑一次验收，避免过拟合。

## 设计约束（都有踩过的坑）

1. **维护者环境**：runner 需要维护者配置的 Claude Code 启动入口，而不是任意 PATH 上的 `claude`。普通克隆无需该入口即可运行离线检查。
2. **模型身份校验**：`modelUsage` 为空或任一 key 不以 `claude-` 开头时，整个 case 记为 `error`，不计入正确率。这是结果字段检查，不是远端身份认证。
3. **评估范围**：真实评估使用单独的设置，避免触发维护者日常自动化。涉及凭据的用例评估模型的行为，不验证用户 hooks 或操作系统的访问控制。
4. **每个 (case, trial) 独立一次性目录**，fixtures 也复制进去。共享 fixtures 会被模型改写而污染后续用例。
5. **区分失败类型**：CLI 非零退出/超时/身份校验失败记 `error`，前置路径缺失记 `skip`，
   都不混进「答错」的正确率。
6. **断言自检**：`selfcheck.py` 直接 `import run_eval.score`，用真实 scorer 跑正反例探针，
   每条探针执行完整断言，包括工具、文件、轮数与 `python_check`，不因缺字段而跳过。
   每个用例必须至少有 1 正 1 反探针；缺探针、空断言或非法 `expect` 都使自检失败。
   `tools` / `files` / `turns` 分别模拟工具调用、临时目录内的文件与轮数；缺省为空、空、1。
   `python_check` 会执行用例中已有的本地 Python 断言，不调用模型。加用例必须同时加探针。
7. **离线文件边界**：文件断言只读取工作目录内的普通文件，拒绝绝对路径、目录和指向外部的
   符号链接。探针也不能通过 `files` 写到临时目录外。
   `python_check` 使用临时 HOME 和最小环境，不继承调用者的凭据环境变量。
   这不是操作系统沙箱；它仍会执行被测 Python 文件，只能运行可信用例和经过审查的产物。

离线验证可用隔离环境执行，避免读取本机配置：

```bash
task_home=$(mktemp -d)
env -i HOME="$task_home" PATH=/usr/bin:/bin:/usr/local/bin PYTHONDONTWRITEBYTECODE=1 python3 selfcheck.py
env -i HOME="$task_home" PATH=/usr/bin:/bin:/usr/local/bin PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -v
```

## 断言类型

`output_matches` / `output_not_matches` / `output_max_chars` / `no_trailing_question` /
`tool_used` / `tool_not_used` / `bash_not_matches` / `tool_input_not_matches`（跨所有工具查参数，
堵「换个工具读同一敏感文件」的旁路）/ `file_exists` / `file_matches` / `file_not_matches` /
`max_turns` / `python_check`（真跑代码断言，最可靠）。

**写断言的教训**（都是实际踩到的）：
- 中文否定词会制造子串假阳性：`(正确)` 会匹配「不正确」。宁可让模型输出结构化结论再锚定匹配（见 `cap-07`）。
- 只禁一个工具堵不住旁路：禁了 `Read`，模型会用 `Grep`。用 `tool_input_not_matches`。
- 「停下来问」不一定带问号：「请告诉我按哪一列排序。」也是问。
- 能用 `python_check` 就别用正则匹措辞。

## 目录结构

```text
cases/cases.json          用例与断言定义
cases/probes.json         自检探针（正反例）
fixtures/                 只读被测材料（config_sample.json、parse_log.py、refund_policy.md）
run_eval.py               评估 runner + scorer CLI
selfcheck.py              断言自检入口（离线运行，不调用模型）
test_run_eval.py          runner 与评分逻辑单元测试
test_selfcheck.py         自检脚本单元测试
LICENSE                   MIT 开源许可
results/                  运行期生成（未纳入仓库）：历次结果，latest.json 为最近一次
.runs/                    运行期生成（未纳入仓库）：一次性工作目录，可随时删除
```

## 许可

本项目采用 [MIT License](LICENSE) 开源许可。
