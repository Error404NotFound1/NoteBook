
# PolyCodeEval L1 CC / Codex 各两次重复：正确性评测与论文对照

- 更新日期：2026-12-26
- 层级：L1
- 样本：随机抽样的 10 个仓库（seed `100787779832677908`）
- 目标 CLI 版本：Claude Code `2.1.177`、Codex `0.139.0`
- 实际生成 CLI：
  - **L1 Claude Code：`2.1.150`**（`cceval-l1:latest` 仍是 2026-12-19 构建的镜像；Dockerfile 已写 `2.1.177`，但镜像未重建）
  - **L1 Codex：`0.139.0`**（`cceval-codex-l1:latest` 于 2026-12-23 构建）
- 评测模式：全部为 `--correctness-only`，只计算 Build / Test / Correctness
- 生成目录：`outputs/cli_20260614_sample10/l1_{cc,codex}_rep{1,2}`
- 评测目录：`evalresults/correctness_only/cli_20260614_sample10/l1_{cc,codex}_rep{1,2}`
- 论文同 10 仓库基线：CC `finalresults/L1/cc_l1_full_sonnet_eval`，Codex `finalresults/L1/codex_l1_full_gpt54_eval`（旧存档原值）
- 说明：论文基线旧日志没有记录实际 CLI 版本。本表只给逐任务结果，不含 F/A/H。

> **版本注意**：L1 CC 两个 arm 实际跑的是 Claude Code `2.1.150`，不是目标版本 `2.1.177`。如果要和 L0/目标版本严格对齐，需要先删除并重建 `cceval-l1:latest`，再重跑 `l1_cc_rep1` / `l1_cc_rep2`；本表记录的是当前实际结果。

## 逐任务对比

格式：`OK passed/total ✓/✗` 表示 Build 成功、测试通过数/总数、是否 Full；`未生成` 表示没有生成输出；`Build 失败` 表示有生成输出但构建或启动失败。

| 仓库 | CC 论文 | CC rep1 | CC rep2 | Codex 论文 | Codex rep1 | Codex rep2 |
| --- | --- | --- | --- | --- | --- | --- |
| `python/Hybrid_Images` | OK 55/55 ✓ | OK 54/55 ✗ | Build 失败 | OK 41/68* ✗ | OK 50/59* ✗ | OK 50/59* ✗ |
| `java/idcenter` | Build 失败 | OK 76/78 ✗ | OK 76/78 ✗ | Build 失败 | OK 69/78 ✗ | OK 69/78 ✗ |
| `go/alice` | OK 30/30 ✓ | OK 30/30 ✓ | OK 30/30 ✓ | OK 30/30 ✓ | OK 30/30 ✓ | OK 30/30 ✓ |
| `go/go-nanoid` | Build 失败 | OK 36/36 ✓ | OK 34/36 ✗ | OK 34/36 ✗ | OK 34/36 ✗ | OK 34/36 ✗ |
| `go/gobreaker` | OK 34/34 ✓ | OK 34/34 ✓ | OK 34/34 ✓ | OK 34/34 ✓ | OK 34/34 ✓ | OK 34/34 ✓ |
| `go/xid` | OK 63/67 ✗ | OK 65/67 ✗ | OK 65/67 ✗ | OK 62/67 ✗ | OK 64/67 ✗ | OK 63/67 ✗ |
| `cpp/graph-cpp` | OK 69/72 ✗ | Build 失败 | 未生成 | OK 68/72 ✗ | Build 失败 | OK 55/72 ✗ |
| `cpp/tinyexpr-plusplus` | OK 52/53 ✗ | 未生成 | OK 52/53 ✗ | OK 28/53 ✗ | OK 49/53 ✗ | OK 50/53 ✗ |
| `javascript/jest-core` | Build 失败 | OK 24/27 ✗ | 未生成 | Build 失败 | OK 27/27 ✓ | OK 27/27 ✓ |
| `javascript/mitt` | Build 失败 | Build 失败 | OK 39/39 ✓ | Build 失败 | Build 失败 | OK 39/39 ✓ |

- L1 CC rep1 未生成：`cpp/tinyexpr-plusplus`。
- L1 CC rep2 未生成：`cpp/graph-cpp`、`javascript/jest-core`。
- Codex rep1、rep2 均已生成全部 10 个任务。
- L1 Codex rep1 的 `failures.json` 里仍留有 `javascript/jest-core`、`javascript/mitt` 的旧失败记录；这两个任务后来已生成成功，当前 `debug` 下有 `_done`，本表按最终结果计数。

\* `python/Hybrid_Images` 的 `test_details` 有重复计数，原始通过数/总数保留为表中值；按测试名去重后：论文 Codex 41/68 → 41/55，新 Codex rep1/rep2 50/59 → 50/55。
