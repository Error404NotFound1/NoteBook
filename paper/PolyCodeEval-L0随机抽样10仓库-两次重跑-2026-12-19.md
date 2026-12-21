# PolyCodeEval：L0/L1 随机抽样 10 个仓库与 CC/Codex 两次重生成命令

- 抽样时间：2026-12-19
- 抽样范围：PolyCodeEval 全部 58 个仓库（每个仓库恰有 1 个 L0 任务和 1 个 L1 任务）
- 语言分布：Python 13、Java 11、Go 12、C++ 11、JavaScript 11
- 抽样方式：Python `random.Random(seed).sample(repos, 10)`，不放回等概率随机抽样
- 随机种子：`100787779832677908`
- 抽中仓库语言分布：Python 1、Java 1、Go 4、C++ 2、JavaScript 2（覆盖全部五种语言）

## 固定 CLI 版本

- 版本基准日期：**2026-05-26**（Asia/Shanghai）
- Claude Code：**`2.1.150`**（NPM 2026-05-23 发布）
- Codex：**`0.133.0`**（NPM 2026-05-21 发布）

| 镜像 | 固定 CLI 版本 |
|---|---|
| `cceval-l0:latest` | Claude Code `2.1.150` |
| `cceval-l1:latest` | Claude Code `2.1.150` |
| `cceval-codex-l0:latest` | Codex `0.133.0` |
| `cceval-codex-l1:latest` | Codex `0.133.0` |

Dockerfile 中固定为：

```dockerfile
ARG CLAUDE_CODE_VERSION=2.1.150
ARG CODEX_VERSION=0.133.0
```

`2.1.152` 和 `0.134.0` 的 NPM 发布时间对应北京时间 2026-05-27，因此不采用。旧实验日志没有记录确切的 CLI 版本，这组版本是按 2026-05-26 当天可用最新稳定版选取的固定值，不是从旧日志直接恢复的版本。

## 1. 抽中的 10 个仓库

| 序号 | 语言 | 仓库 |
|---:|---|---|
| 1 | Python | Hybrid_Images |
| 2 | Java | idcenter |
| 3 | Go | alice |
| 4 | Go | go-nanoid |
| 5 | Go | gobreaker |
| 6 | Go | xid |
| 7 | C++ | graph-cpp |
| 8 | C++ | tinyexpr-plusplus |
| 9 | JavaScript | jest-core |
| 10 | JavaScript | mitt |

抽样脚本的核心逻辑：

```python
import random

seed = 100787779832677908
rng = random.Random(seed)
picked = rng.sample(repos, 10)  # repos 为 58 个仓库的列表
```

如需复核，使用同一 Python 版本、相同的 58 个仓库顺序和相同 seed，可复现同一组 10 个样本。

## 2. 生成组合与输出目录

沿用之前「两次重新生成」的要求：每个组合都有 `rep1`、`rep2` 两个独立输出目录。
共 4 个组合 × 2 次 × 10 个仓库 = 80 次 L0/L1 任务生成。

| Level | 方法 | 模型 | rep1 输出目录 | rep2 输出目录 |
|---|---|---|---|---|
| L0 | Claude Code | `claude-sonnet-4-6` | `outputs/cli_20260526_sample10/l0_cc_rep1` | `outputs/cli_20260526_sample10/l0_cc_rep2` |
| L0 | Codex | `gpt-5.4` | `outputs/cli_20260526_sample10/l0_codex_rep1` | `outputs/cli_20260526_sample10/l0_codex_rep2` |
| L1 | Claude Code | `claude-sonnet-4-6` | `outputs/cli_20260526_sample10/l1_cc_rep1` | `outputs/cli_20260526_sample10/l1_cc_rep2` |
| L1 | Codex | `gpt-5.4` | `outputs/cli_20260526_sample10/l1_codex_rep1` | `outputs/cli_20260526_sample10/l1_codex_rep2` |

以上 8 个输出目录已预先创建（空目录）。

> Codex 主命令按论文配置使用 `gpt-5.4`。如果只想先做低成本验证，可以把 `--model gpt-5.4` 换成之前已验证可用的 `gpt-5.4-mini`，但建议把输出目录里的 `gpt54` 改成 `gpt54mini`，避免不同模型混在同一目录。
>
> 如果这次只想先跑一轮，只执行每个组合的 rep1 命令即可。

## 3. 公共准备：进入仓库、加载环境、定义任务列表

以下准备块在同一个终端会话中执行一次即可。如果新开终端，需要重新执行。

```bash
cd /Users/ybw/Code/PolyCodeEval
set -a && source .env && set +a

L0_TASKS=(
  datasets/python/Hybrid_Images/tasks/L0_Hybrid_Images
  datasets/java/idcenter/tasks/L0_idcenter
  datasets/go/alice/tasks/L0_alice
  datasets/go/go-nanoid/tasks/L0_go-nanoid
  datasets/go/gobreaker/tasks/L0_gobreaker
  datasets/go/xid/tasks/L0_xid
  datasets/cpp/graph-cpp/tasks/L0_graph-cpp
  datasets/cpp/tinyexpr-plusplus/tasks/L0_tinyexpr-plusplus
  datasets/javascript/jest-core/tasks/L0_jest-core
  datasets/javascript/mitt/tasks/L0_mitt
)

L1_TASKS=(
  datasets/python/Hybrid_Images/tasks/L1_Hybrid_Images
  datasets/java/idcenter/tasks/L1_idcenter
  datasets/go/alice/tasks/L1_alice
  datasets/go/go-nanoid/tasks/L1_go-nanoid
  datasets/go/gobreaker/tasks/L1_gobreaker
  datasets/go/xid/tasks/L1_xid
  datasets/cpp/graph-cpp/tasks/L1_graph-cpp
  datasets/cpp/tinyexpr-plusplus/tasks/L1_tinyexpr-plusplus
  datasets/javascript/jest-core/tasks/L1_jest-core
  datasets/javascript/mitt/tasks/L1_mitt
)
```

已核对：上述 10 个 L0 任务和 10 个 L1 任务目录均存在，L0/L1 批处理脚本均能正确发现。

## 4. 第 1 套：L0 × Claude Code

```bash
# L0 Claude Code rep1
caffeinate -di python3 scripts/L0_proxy/cc/run_cc_l0_batch.py \
  --task "${L0_TASKS[@]}" \
  --model claude-sonnet-4-6 \
  --output-dir outputs/cli_20260526_sample10/l0_cc_rep1 \
  --resume

# L0 Claude Code rep2
caffeinate -di python3 scripts/L0_proxy/cc/run_cc_l0_batch.py \
  --task "${L0_TASKS[@]}" \
  --model claude-sonnet-4-6 \
  --output-dir outputs/cli_20260526_sample10/l0_cc_rep2 \
  --resume
```

## 5. 第 2 套：L0 × Codex

```bash
# L0 Codex rep1
caffeinate -di python3 scripts/L0_proxy/codex/run_codex_l0_batch.py \
  --task "${L0_TASKS[@]}" \
  --model gpt-5.4 \
  --output-dir outputs/cli_20260526_sample10/l0_codex_rep1 \
  --resume

# L0 Codex rep2
caffeinate -di python3 scripts/L0_proxy/codex/run_codex_l0_batch.py \
  --task "${L0_TASKS[@]}" \
  --model gpt-5.4 \
  --output-dir outputs/cli_20260526_sample10/l0_codex_rep2 \
  --resume
```

## 6. 第 3 套：L1 × Claude Code

```bash
# L1 Claude Code rep1
caffeinate -di python3 scripts/L1_proxy/cc/run_cc_l1_batch.py \
  --task "${L1_TASKS[@]}" \
  --model claude-sonnet-4-6 \
  --output-dir outputs/cli_20260526_sample10/l1_cc_rep1 \
  --resume

# L1 Claude Code rep2
caffeinate -di python3 scripts/L1_proxy/cc/run_cc_l1_batch.py \
  --task "${L1_TASKS[@]}" \
  --model claude-sonnet-4-6 \
  --output-dir outputs/cli_20260526_sample10/l1_cc_rep2 \
  --resume
```

## 7. 第 4 套：L1 × Codex

```bash
# L1 Codex rep1
caffeinate -di python3 scripts/L1_proxy/codex/run_codex_l1_batch.py \
  --task "${L1_TASKS[@]}" \
  --model gpt-5.4 \
  --output-dir outputs/cli_20260526_sample10/l1_codex_rep1 \
  --resume

# L1 Codex rep2
caffeinate -di python3 scripts/L1_proxy/codex/run_codex_l1_batch.py \
  --task "${L1_TASKS[@]}" \
  --model gpt-5.4 \
  --output-dir outputs/cli_20260526_sample10/l1_codex_rep2 \
  --resume
```

## 8. 运行注意

- 每条生成命令都已用 `caffeinate -di` 包裹：`-d` 防止显示器休眠，`-i` 防止系统空闲休眠；Python 命令结束后自动解除。
- 同一套配置的 `rep1` 和 `rep2` 使用同一个 Docker 容器名，**不要并发执行**；应等 rep1 跑完再跑 rep2。
- L0 和 L1、Claude Code 和 Codex 使用不同的容器名（`cceval-l0-worker`、`cceval-l1-worker`、`cceval-codex-l0-worker`、`cceval-codex-l1-worker`），可以并发，但建议串行以避免 API 限流和资源争用。
- 四个镜像 `cceval-l0:latest`、`cceval-l1:latest`、`cceval-codex-l0:latest`、`cceval-codex-l1:latest` 已重建并固定为 **2026-05-26**（北京时间，对应服务器 `polycodeeval/unified:all` 镜像创建时间 17:18）可用的最新稳定版：**Claude Code `2.1.150`**（NPM 2026-05-23 发布）、**Codex `0.133.0`**（NPM 2026-05-21 发布）。`2.1.152` 和 `0.134.0` 的 NPM 发布时间在北京时间 2026-05-27 凌晨，因此不计入 5 月 26 日版本。旧实验日志未记录实际 CLI 版本，无法确认论文旧实验使用的确切版本。
- 之前用 Claude Code `2.1.353` 生成的 partial 结果已备份到 `output/_backup_cli2.1.353_20261219/cc_l0_openlux_sonnet46_sample10_rep1_partial`，`outputs/cli_20260526_sample10/l0_cc_rep1` 已清空为新的 rep1 输出目录，避免 `--resume` 跳过旧版本已完成的任务。
- 两个 L1 输出目录已预先创建。首次运行时没有 `_done` 标记，会正常执行全部任务；中途中断后用同一条命令重跑，已完成任务会被跳过。
- 每个任务完成后会写入 `debug/{language}/{project}/L{level}_{project}/usage.json` 和对应的响应 JSON；`summary.json` 在本次 10 个任务全部结束后写出。
- 不要把不同组合或不同重复次数的结果写入同一个输出目录。

## 9. 启动前清理/重启容器

四个生成脚本会自动执行 `docker run`，不需要手动启动容器；容器会在命令开始时自动创建。但切换 CLI 版本后必须删除旧容器，**不要用 `docker restart`**（`docker restart` 会继续使用旧容器里的旧镜像版本）。在开始任何一批生成前执行一次：

```bash
# 确保没有正在运行的旧 worker
docker rm -f cceval-l0-worker cceval-l1-worker cceval-codex-l0-worker cceval-codex-l1-worker 2>/dev/null || true

# 确认清理后没有 worker，且镜像版本正确
docker ps --filter name=cceval --format '{{.Names}} {{.Status}}'
docker run --rm --entrypoint claude cceval-l0:latest --version
docker run --rm --entrypoint claude cceval-l1:latest --version
docker run --rm --entrypoint codex cceval-codex-l0:latest --version
docker run --rm --entrypoint codex cceval-codex-l1:latest --version
```

期望看到的版本是 `2.1.150 (Claude Code)` 和 `codex-cli 0.133.0`。

如果希望在 rep1 和 rep2 之间彻底重建容器（避免任何容器级状态复用），可以在两次运行之间执行对应容器的清理命令，例如 L0 Claude Code 用：

```bash
docker rm -f cceval-l0-worker
```

然后继续运行 rep2 命令即可；脚本会自动重新启动容器。

## 10. 与论文旧实验的配置一致性说明

**已经保持一致的部分：**

- 任务定义、L0/L1 的 `prompt.md`、`task.json`、`run_config.json` 没有改动；文件修改时间显示 L0 prompt 最后修改于 2026-06-14、L1 prompt 最后修改于 2026-06-15，之后未再改动。
- 模型别名相同：Claude Code 用 `claude-sonnet-4-6`，Codex 用 `gpt-5.4`。
- 调用方式相同：CC 仍使用 `--permission-mode bypassPermissions --output-format json --max-turns 80`；Codex 仍使用 `codex exec --ephemeral --dangerously-bypass-approvals-and-sandbox --skip-git-repo-check --json`；没有额外设置 temperature，符合论文中 agent 使用 CLI 默认采样的说明。
- 工作区构造、prompt 注入、结果回收和 `generated_outputs/{language}/{project}/{task}` 布局没有改动。

**不能保证与论文旧实验完全相同的部分：**

- 旧日志没有记录 Claude Code / Codex CLI 版本，旧镜像已不在本机、服务器上也没有存留的 L0/L1 生成镜像。当前固定的 `2.1.150` 和 `0.133.0` 是按 2026-05-26 当天（北京时间）可用的最新稳定版选择的，不是从旧日志直接恢复的确切版本。
- 当前 API 提供方从旧 `.env` 中的 `https://yunwu.ai/v1` 换成了 `https://api.openlux.ai/v1`。模型名相同，但不同网关背后实际提供的模型快照、限流和服务端设置无法保证一致。
- 当前是 10 个仓库、每个组合重复 2 次的抽样复跑，不是论文的 58 个仓库全量实验；结果不能直接替换论文表格数字。
- 两次生成本身有随机性；即使配置相同，也不会得到完全相同的结果。

因此，这批复跑应表述为：**相同 benchmark 任务、相同模型别名和相近 CLI 版本的抽样重复实验**；不能宣称为论文结果的严格逐比特复现。

## 11. 评测规划与命令

### 11.1 评测结果目录

评测结果统一放在 `evalresults/cli_20260526_sample10/`，与生成目录一一对应：

| 生成目录 | 评测结果目录 |
|---|---|
| `outputs/cli_20260526_sample10/l0_cc_rep1` | `evalresults/cli_20260526_sample10/l0_cc_rep1` |
| `outputs/cli_20260526_sample10/l0_cc_rep2` | `evalresults/cli_20260526_sample10/l0_cc_rep2` |
| `outputs/cli_20260526_sample10/l0_codex_rep1` | `evalresults/cli_20260526_sample10/l0_codex_rep1` |
| `outputs/cli_20260526_sample10/l0_codex_rep2` | `evalresults/cli_20260526_sample10/l0_codex_rep2` |
| `outputs/cli_20260526_sample10/l1_cc_rep1` | `evalresults/cli_20260526_sample10/l1_cc_rep1` |
| `outputs/cli_20260526_sample10/l1_cc_rep2` | `evalresults/cli_20260526_sample10/l1_cc_rep2` |
| `outputs/cli_20260526_sample10/l1_codex_rep1` | `evalresults/cli_20260526_sample10/l1_codex_rep1` |
| `outputs/cli_20260526_sample10/l1_codex_rep2` | `evalresults/cli_20260526_sample10/l1_codex_rep2` |

这 8 个评测目录已预先创建（空目录）。每个评测目录最终包含：

```text
evalresults/cli_20260526_sample10/<arm>/
├── summary.json
└── {language}/
    └── {project}/
        └── L0_{project}.json 或 L1_{project}.json
```

### 11.2 生成完成情况（2026-12-20 检查时）

- `l0_cc_rep1`：生成 6/10，失败 4 个（4 个任务写入了 `failures.json`）。
- `l0_cc_rep2`：生成 6/10，失败 4 个。
- `l0_codex_rep1`：生成 10/10，**可完整评测**。
- `l0_codex_rep2`：检查时仍在运行，尚未完成，暂不要评测。
- `l1_cc_rep1`、`l1_cc_rep2`、`l1_codex_rep1`、`l1_codex_rep2`：还没有生成结果。

CC 的 4 个失败任务为 `java/idcenter`、`cpp/graph-cpp`、`cpp/tinyexpr-plusplus`、`javascript/jest-core`。

对 CC 的两套评测，建议仍然按全部 10 个任务跑：缺失的 4 个生成输出会被评测器当成空提交并计为失败，这样分母仍为 10，和论文全量结果里把生成失败计入结果的口径一致。如果只想看成功生成的任务，请只把实际存在的任务传给 `--task`，不要和全 10 个任务的结果混在一起。

### 11.3 启动评测（4×2=8 个输出文件夹，每个一条命令）

`scripts/run_l0_eval.py` 和 `scripts/run_l1_eval.py` 的 `--task` 已改成可以一次传入多个任务目录。因此每个生成文件夹只需要一条命令，不再需要逐任务循环。

先在同一终端执行第 3 节的公共准备（加载 `.env`、定义 `L0_TASKS` / `L1_TASKS`），然后按下面的命令分别评测。

**当前可以直接启动的 L0 评测：**

```bash
# l0_cc_rep1
caffeinate -di python3 scripts/run_l0_eval.py \
  --task "${L0_TASKS[@]}" \
  --solver precomputed:outputs/cli_20260526_sample10/l0_cc_rep1/generated_outputs \
  --output evalresults/cli_20260526_sample10/l0_cc_rep1 \
  --judge-provider openai --judge-model gpt-5.4 --workers 4

# l0_cc_rep2
caffeinate -di python3 scripts/run_l0_eval.py \
  --task "${L0_TASKS[@]}" \
  --solver precomputed:outputs/cli_20260526_sample10/l0_cc_rep2/generated_outputs \
  --output evalresults/cli_20260526_sample10/l0_cc_rep2 \
  --judge-provider openai --judge-model gpt-5.4 --workers 4

# l0_codex_rep1
caffeinate -di python3 scripts/run_l0_eval.py \
  --task "${L0_TASKS[@]}" \
  --solver precomputed:outputs/cli_20260526_sample10/l0_codex_rep1/generated_outputs \
  --output evalresults/cli_20260526_sample10/l0_codex_rep1 \
  --judge-provider openai --judge-model gpt-5.4 --workers 4
```

**等生成完成后启动：**

```bash
# l0_codex_rep2
caffeinate -di python3 scripts/run_l0_eval.py \
  --task "${L0_TASKS[@]}" \
  --solver precomputed:outputs/cli_20260526_sample10/l0_codex_rep2/generated_outputs \
  --output evalresults/cli_20260526_sample10/l0_codex_rep2 \
  --judge-provider openai --judge-model gpt-5.4 --workers 4

# l1_cc_rep1
caffeinate -di python3 scripts/run_l1_eval.py \
  --task "${L1_TASKS[@]}" \
  --solver precomputed:outputs/cli_20260526_sample10/l1_cc_rep1/generated_outputs \
  --output evalresults/cli_20260526_sample10/l1_cc_rep1 \
  --judge-provider openai --judge-model gpt-5.4 --workers 4

# l1_cc_rep2
caffeinate -di python3 scripts/run_l1_eval.py \
  --task "${L1_TASKS[@]}" \
  --solver precomputed:outputs/cli_20260526_sample10/l1_cc_rep2/generated_outputs \
  --output evalresults/cli_20260526_sample10/l1_cc_rep2 \
  --judge-provider openai --judge-model gpt-5.4 --workers 4

# l1_codex_rep1
caffeinate -di python3 scripts/run_l1_eval.py \
  --task "${L1_TASKS[@]}" \
  --solver precomputed:outputs/cli_20260526_sample10/l1_codex_rep1/generated_outputs \
  --output evalresults/cli_20260526_sample10/l1_codex_rep1 \
  --judge-provider openai --judge-model gpt-5.4 --workers 4

# l1_codex_rep2
caffeinate -di python3 scripts/run_l1_eval.py \
  --task "${L1_TASKS[@]}" \
  --solver precomputed:outputs/cli_20260526_sample10/l1_codex_rep2/generated_outputs \
  --output evalresults/cli_20260526_sample10/l1_codex_rep2 \
  --judge-provider openai --judge-model gpt-5.4 --workers 4
```

### 11.4 评测注意

- **不要评测还没生成的目录**：空目录会被当成生成失败的提交写入 result JSON；之后即使补上生成结果，同一评测目录下的结果也会因为缓存而被跳过。
- 评测跑的是 `precomputed:<生成目录>/generated_outputs`，每个 arm 必须用对应的生成目录，不能混用。
- 论文对齐的 judge 命令里显式写的是 `--judge-model gpt-5.4`。当前 `.env` 里的 `OPENAI_MODEL` 是 `gpt-5.4-mini`，如果省略 `--judge-model` 会用到 mini，Faithfulness/Architecture 数字就不一致。
- 如果只检查 Build/Test，不跑 judge，在命令里加 `--correctness-only`，并且务必换一个独立的评测目录名（例如 `..._correctness_only`）；否则之后在同一目录做完整评分时，缓存会跳过 F/A/H。
- 评测运行器每次完成一个任务都会重写该评测目录的 `summary.json`；等 10 个任务都结束后，该目录的 `summary.json` 才是完整的 10 任务汇总。
- 中断后直接重跑同一条命令即可：已有且 schema 当前的结果会被复用，不会重复评测。
- 评测用 `docker run --rm` 创建独立临时容器，不会停止或删除正在运行的生成容器；但会争用 CPU 和 API，建议等 `l0_codex_rep2` 生成完成后再扩大并行度。

### 11.5 只评测正确性（4×2=8 条命令）

只跑 Build/Test/Correctness，不调用 LLM judge，因此不使用 `--judge-model`，统一加 `--correctness-only`。

结果单独放在 `evalresults/correctness_only/cli_20260526_sample10/<arm>/`，不要和之后做四维评分的 `evalresults/cli_20260526_sample10/<arm>/` 混用，避免正确性结果被缓存后跳过 F/A/H。

先在同一终端执行第 3 节的公共准备（加载 `.env`、定义 `L0_TASKS` / `L1_TASKS`）。

```bash
# 1. L0 × Claude Code rep1
caffeinate -di python3 scripts/run_l0_eval.py \
  --task "${L0_TASKS[@]}" \
  --solver precomputed:outputs/cli_20260526_sample10/l0_cc_rep1/generated_outputs \
  --output evalresults/correctness_only/cli_20260526_sample10/l0_cc_rep1 \
  --correctness-only --workers 4

# 2. L0 × Claude Code rep2
caffeinate -di python3 scripts/run_l0_eval.py \
  --task "${L0_TASKS[@]}" \
  --solver precomputed:outputs/cli_20260526_sample10/l0_cc_rep2/generated_outputs \
  --output evalresults/correctness_only/cli_20260526_sample10/l0_cc_rep2 \
  --correctness-only --workers 4

# 3. L0 × Codex rep1
caffeinate -di python3 scripts/run_l0_eval.py \
  --task "${L0_TASKS[@]}" \
  --solver precomputed:outputs/cli_20260526_sample10/l0_codex_rep1/generated_outputs \
  --output evalresults/correctness_only/cli_20260526_sample10/l0_codex_rep1 \
  --correctness-only --workers 4

# 4. L0 × Codex rep2（生成完成后再运行）
caffeinate -di python3 scripts/run_l0_eval.py \
  --task "${L0_TASKS[@]}" \
  --solver precomputed:outputs/cli_20260526_sample10/l0_codex_rep2/generated_outputs \
  --output evalresults/correctness_only/cli_20260526_sample10/l0_codex_rep2 \
  --correctness-only --workers 4

# 5. L1 × Claude Code rep1（生成完成后再运行）
caffeinate -di python3 scripts/run_l1_eval.py \
  --task "${L1_TASKS[@]}" \
  --solver precomputed:outputs/cli_20260526_sample10/l1_cc_rep1/generated_outputs \
  --output evalresults/correctness_only/cli_20260526_sample10/l1_cc_rep1 \
  --correctness-only --workers 4

# 6. L1 × Claude Code rep2（生成完成后再运行）
caffeinate -di python3 scripts/run_l1_eval.py \
  --task "${L1_TASKS[@]}" \
  --solver precomputed:outputs/cli_20260526_sample10/l1_cc_rep2/generated_outputs \
  --output evalresults/correctness_only/cli_20260526_sample10/l1_cc_rep2 \
  --correctness-only --workers 4

# 7. L1 × Codex rep1（生成完成后再运行）
caffeinate -di python3 scripts/run_l1_eval.py \
  --task "${L1_TASKS[@]}" \
  --solver precomputed:outputs/cli_20260526_sample10/l1_codex_rep1/generated_outputs \
  --output evalresults/correctness_only/cli_20260526_sample10/l1_codex_rep1 \
  --correctness-only --workers 4

# 8. L1 × Codex rep2（生成完成后再运行）
caffeinate -di python3 scripts/run_l1_eval.py \
  --task "${L1_TASKS[@]}" \
  --solver precomputed:outputs/cli_20260526_sample10/l1_codex_rep2/generated_outputs \
  --output evalresults/correctness_only/cli_20260526_sample10/l1_codex_rep2 \
  --correctness-only --workers 4
```
