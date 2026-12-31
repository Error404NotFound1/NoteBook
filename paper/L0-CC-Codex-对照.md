

# PolyCodeEval L0 CC / Codex / ChatDev GPT-5.4：正确性评测与论文对照

- 更新日期：2026-12-27
- 层级：L0
- 样本：随机抽样的 10 个仓库（seed `100787779832677908`）
- CLI 版本：Claude Code `2.1.177`、Codex `0.139.0`
- 评测模式：全部为 `--correctness-only`，只计算 Build / Test / Correctness
- 生成目录：`outputs/cli_20260614_sample10/l0_{cc,codex}_rep{1,2}`
- 评测目录：`evalresults/correctness_only/cli_20260614_sample10/l0_{cc,codex}_rep{1,2}`
- 论文同 10 仓库基线：CC `finalresults/L0/cc_l0_full_sonnet_eval_new`，Codex `finalresults/L0/codex_l0_full_gpt54_eval`（旧存档原值）
- 说明：论文基线旧日志没有记录实际 CLI 版本。本表只给逐任务结果，不含 F/A/H。
- 追加（2026-12-27）：ChatDev + GPT-5.4 的 rep1/rep2 对照，见文末。

## 逐任务对比

格式：`OK passed/total ✓/✗` 表示 Build 成功、测试通过数/总数、是否 Full；`未生成` 表示没有生成输出；`Build 失败` 表示有生成输出但构建或启动失败。

| 仓库 | CC 论文 | CC rep1 | CC rep2 | Codex 论文 | Codex rep1 | Codex rep2 |
| --- | --- | --- | --- | --- | --- | --- |
| `python/Hybrid_Images` | OK 41/68* ✗ | 未生成 | OK 54/55 ✗ | OK 41/68* ✗ | OK 54/55 ✗ | OK 41/68* ✗ |
| `java/idcenter` | OK 26/31† ✗ | Build 失败 | 未生成 | OK 67/78 ✗ | OK 69/78 ✗ | OK 69/78 ✗ |
| `go/alice` | OK 30/30 ✓ | OK 30/30 ✓ | OK 30/30 ✓ | OK 30/30 ✓ | OK 30/30 ✓ | OK 30/30 ✓ |
| `go/go-nanoid` | OK 34/36 ✗ | OK 36/36 ✓ | OK 36/36 ✓ | OK 33/36 ✗ | OK 34/36 ✗ | OK 33/36 ✗ |
| `go/gobreaker` | OK 34/34 ✓ | OK 34/34 ✓ | OK 34/34 ✓ | OK 34/34 ✓ | OK 34/34 ✓ | OK 34/34 ✓ |
| `go/xid` | OK 65/67 ✗ | OK 65/67 ✗ | OK 65/67 ✗ | Build 失败 | Build 失败 | Build 失败 |
| `cpp/graph-cpp` | OK 68/72 ✗ | 未生成 | 未生成 | OK 69/72 ✗ | OK 69/72 ✗ | OK 69/72 ✗ |
| `cpp/tinyexpr-plusplus` | OK 48/53 ✗ | 未生成 | 未生成 | OK 50/53 ✗ | OK 50/53 ✗ | OK 50/53 ✗ |
| `javascript/jest-core` | OK 19/27 ✗ | OK 27/27 ✓ | OK 19/27 ✗ | Build 失败 | Build 失败 | Build 失败 |
| `javascript/mitt` | Build 失败 | OK 39/39 ✓ | OK 39/39 ✓ | Build 失败 | Build 失败 | Build 失败 |

- CC rep1 未生成：`python/Hybrid_Images`、`cpp/graph-cpp`、`cpp/tinyexpr-plusplus`。
- CC rep2 未生成：`java/idcenter`、`cpp/graph-cpp`、`cpp/tinyexpr-plusplus`。
- Codex rep1、rep2 均已生成全部 10 个任务。

\* `python/Hybrid_Images` 的 `test_details` 有重复计数：原始 41/68，按测试名去重后为 41/55（14 个失败）。论文两列和 Codex rep2 使用原始 41/68，本表按原始值显示。

† 论文 CC 的 `java/idcenter` 只记录了 26/31 个测试，而论文 Codex 和当前测试套件是 78 个；两者可能不是同一测试版本。

## ChatDev GPT-5.4 对照（2026-12-27 补）

- 生成目录：`outputs/chatdev_20260614_sample10/l0_chatdev_gpt54_rep{1,2}`
- 评测目录：`evalresults/correctness_only/chatdev_20260614_sample10/l0_chatdev_gpt54_rep{1,2}`
- 论文同 10 仓库基线：`finalresults/L0/chatdev_l0_full_gpt54_eval`
- 评测模式：`--correctness-only`
- 生成情况：rep1 生成 10/10；rep2 生成 8/10，`cpp/graph-cpp`、`cpp/tinyexpr-plusplus` 在生成阶段分别因 API 超时/连接错误失败，没有生成输出。
- 正确性 Full：论文 ChatDev GPT-5.4、rep1、rep2 均为 1/10。

| 仓库 | ChatDev 论文 GPT-5.4 | ChatDev rep1 | ChatDev rep2 |
| --- | --- | --- | --- |
| `python/Hybrid_Images` | OK 54/55 ✗ | OK 54/55 ✗ | OK 54/55 ✗ |
| `java/idcenter` | Build 失败 | Build 失败 | Build 失败 |
| `go/alice` | OK 30/30 ✓ | OK 29/30 ✗ | OK 29/30 ✗ |
| `go/go-nanoid` | Build 失败 | Build 失败 | Build 失败 |
| `go/gobreaker` | Build 失败 | OK 34/34 ✓ | OK 34/34 ✓ |
| `go/xid` | Build 失败 | Build 失败 | Build 失败 |
| `cpp/graph-cpp` | Build 失败 | OK 68/72 ✗ | 未生成 |
| `cpp/tinyexpr-plusplus` | OK 49/53 ✗ | Build 失败 | 未生成 |
| `javascript/jest-core` | OK 19/27 ✗ | OK 19/27 ✗ | OK 19/27 ✗ |
| `javascript/mitt` | Build 失败 | Build 失败 | Build 失败 |

‡ rep2 的 `cpp/graph-cpp`、`cpp/tinyexpr-plusplus` 在评测目录中有 `compile_error` 记录，但原因是生成阶段没有产出，评测按空提交计失败；表中按生成状态记为“未生成”。
