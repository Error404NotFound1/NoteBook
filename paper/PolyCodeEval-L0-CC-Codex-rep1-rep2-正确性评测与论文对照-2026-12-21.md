# PolyCodeEval L0 CC / Codex 各两次重复：正确性评测与论文对照

- 日期：2026-12-21
- 层级：L0
- 样本：随机抽样的 10 个仓库（seed `100787779832677908`）
- 方法：
  - Claude Code：`claude-sonnet-4-6`，CLI `2.1.150`
  - Codex：`gpt-5.4`，CLI `0.133.0`
- 评测模式：全部为 `--correctness-only`，只计算 Build / Test / Correctness；没有 F/A/H
- 生成目录：`outputs/cli_20260526_sample10/l0_{cc,codex}_rep{1,2}`
- 评测目录：`evalresults/correctness_only/cli_20260526_sample10/l0_{cc,codex}_rep{1,2}`
- Codex rep1 apt 重跑目录：`evalresults/correctness_only/cli_20260526_sample10_retry/l0_codex_rep1_apt`
- 论文同 10 仓库基线：
  - Claude Code：`finalresults/L0/cc_l0_full_sonnet_eval_new`
  - Codex：`finalresults/L0/codex_l0_full_gpt54_eval`

## 1. 计算口径

- 未生成成功按不通过处理：Build=0、Full=0、C=0；Build 和 Full 的分母是 10。
- Build 来自每个任务结果 JSON 的 `build_status == "ok"`。
- Test 是论文口径：仅对 Build 成功任务取每任务测试通过率的等权平均；Build 失败任务不进入条件 Test 的分母。
- Full 是 `passed == true` 的 10 任务比例。
- 平均 C 是每任务 0–5 分 Correctness 的平均值；未生成或 Build 失败的任务为 0。它不是论文的总分（本轮没有 F/A/H）。
- 控制台的 `TOTAL xxx/yyy` 是按测试用例数加权的通过率，不是论文的 Test 指标；两者可能不同。

## 2. 总体结果（CC / Codex 并排）

表中每个指标都按 **CC / Codex** 的顺序给出：

| 批次 | 生成成功 CC / Codex | Build CC / Codex | Test CC / Codex（条件均值） | Full CC / Codex | 平均 C CC / Codex |
|---|---|---|---|---|---|
| 论文同 10 仓库（旧存档原值） | — | 90.0% / 70.0% | 87.9%（9 任务）/ 89.7%（7 任务） | 20.0% / 20.0% | 3.9550 / 3.1401 |
| rep1 | 6/10 / 10/10 | 60.0% / 80.0% | 96.9%（6）/ 94.9%（8） | 30.0% / 20.0% | 2.9065 / 3.7948 |
| rep2 | 6/10 / 10/10 | 40.0% / 70.0% | 97.5%（4，官方）/ 95.8%（7） | 20.0% / 20.0% | 1.9494 / 3.3529 |
| 两轮均值 | 6/10 / 10/10 | 50.0% / 75.0% | 97.2%（官方）/ 95.3% | 25.0% / 20.0% | 2.4280 / 3.5738 |

注 1：CC rep2 的 `go/alice` 测试在第 14 个用例后因 nil handler panic 终止，评测器只记录了 14 个已执行用例。若按该任务完整的 30 个黑盒测试作为分母，则 `go/alice` 为 13/30（43.3%），CC rep2 的条件 Test 变为 **85.1%**，平均 C 变为 **1.7017**；CC 两轮均值相应变为 Test **91.0%**、平均 C **2.3041**。表中保留 evaluator 的官方输出口径。

注 2：论文旧存档 `Hybrid_Images` 的 `test_details` 有重复计数：记录了 68 条但只有 55 个唯一测试，13 个失败测试各重复一次；旧 stdout 实际为 41 passed / 14 failed / 55 tests。按 55 个唯一测试修正后：

- 论文 CC 同 10 仓库：Test 87.9% → **89.5%**，平均 C 3.9550 → **4.0263**
- 论文 Codex 同 10 仓库：Test 89.7% → **91.8%**，平均 C 3.1401 → **3.2114**

该任务在旧结果中未 Full，因此 Build / Full 不变。上表使用旧存档原值。

注 3：论文 CC 的 `java/idcenter` 旧结果只记录了 31 个测试（26/31），而论文 Codex 的旧结果和当前测试套件是 78 个测试；论文 CC 的这个基线可能与当前测试套件不是同一版本。

注 4：Codex rep1 初测有 3 个任务因 `apt-get` 访问 `mirrors.aliyun.com` 失败；这些任务已重跑并替换进本表。原始失败结果仍保存在 `evalresults/correctness_only/cli_20260526_sample10/l0_codex_rep1`，重跑结果在 `evalresults/correctness_only/cli_20260526_sample10_retry/l0_codex_rep1_apt`。修复前 Codex rep1 为 Build 50.0%、Test 96.5%（5 个任务）、Full 20.0%、平均 C 2.4119；修复后 Test 分母增加为 8 个任务。详见第 7 节。

## 3. 逐任务对比（CC / Codex 分组）

格式：`OK passed/total ✓/✗` 表示 Build 成功、测试通过数/总数、是否 Full；`未生成` 表示没有生成输出；`Build 失败` 表示生成后构建失败。表中列按方法分组：先 CC 三列（论文 / rep1 / rep2），再 Codex 三列（论文 / rep1 / rep2）。

| 仓库                    | CC 论文             | CC rep1    | CC rep2          | Codex 论文          | Codex rep1        | Codex rep2        |
| --------------------- | ----------------- | ---------- | ---------------- | ----------------- | ----------------- | ----------------- |
| python/Hybrid_Images  | OK 41/68（注2）✗     | OK 54/55 ✗ | Build 失败（pip 超时） | OK 41/68（注2）✗     | OK 54/55 ✗        | OK 54/55 ✗        |
| java/idcenter         | OK 26/31（注3）✗     | 未生成        | 未生成              | OK 67/78 ✗        | OK 67/78（apt 重跑）✗ | OK 67/78 ✗        |
| go/alice              | OK 30/30 ✓        | OK 30/30 ✓ | OK 13/14（注1）✗    | OK 30/30 ✓        | OK 30/30 ✓        | OK 30/30 ✓        |
| go/go-nanoid          | OK 34/36 ✗        | OK 31/36 ✗ | OK 36/36 ✓       | OK 33/36 ✗        | OK 33/36 ✗        | OK 34/36 ✗        |
| go/gobreaker          | OK 34/34 ✓        | OK 34/34 ✓ | OK 34/34 ✓       | OK 34/34 ✓        | OK 34/34 ✓        | OK 34/34 ✓        |
| go/xid                | OK 65/67 ✗        | OK 65/67 ✗ | OK 65/67 ✗       | Build 失败（compile） | OK 62/67 ✗        | Build 失败（compile） |
| cpp/graph-cpp         | OK 68/72 ✗        | 未生成        | 未生成              | OK 69/72 ✗        | OK 68/72（apt 重跑）✗ | OK 69/72 ✗        |
| cpp/tinyexpr-plusplus | OK 48/53 ✗        | 未生成        | 未生成              | OK 50/53 ✗        | OK 51/53（apt 重跑）✗ | OK 51/53 ✗        |
| javascript/jest-core  | OK 19/27 ✗        | 未生成        | 未生成              | Build 失败（runtime） | Build 失败（compile） | Build 失败（compile） |
| javascript/mitt       | Build 失败（runtime） | OK 39/39 ✓ | Build 失败（chai）   | Build 失败（runtime） | Build 失败（chai）    | Build 失败（chai）    |

- CC rep1 Full：`go/alice`、`go/gobreaker`、`javascript/mitt`。
- CC rep2 Full：`go/go-nanoid`、`go/gobreaker`。
- Codex rep1、rep2 Full：都是 `go/alice`、`go/gobreaker`（与论文 CC/Codex 的 Full 集合相同）。
- 四次新实验里，只有 `go/gobreaker` 每次都 Full。

## 4. 与原论文基线的差异（CC / Codex 并排）

| 对比                    |  Build 差 |        Test 差 |   Full 差 |  平均 C 差 |
| --------------------- | -------: | ------------: | -------: | ------: |
| CC rep1 − 论文 CC       | -30.0 pp |       +9.0 pp | +10.0 pp | -1.0485 |
| CC rep2 − 论文 CC       | -50.0 pp | +9.6 pp（官方口径） |   0.0 pp | -2.0056 |
| Codex rep1 − 论文 Codex | +10.0 pp |       +5.1 pp |   0.0 pp | +0.6547 |
| Codex rep2 − 论文 Codex |   0.0 pp |       +6.1 pp |   0.0 pp | +0.2128 |

- **Build**：CC 两轮都显著低于论文基线，原因是相同的 4 个任务未生成成功（`java/idcenter`、`cpp/graph-cpp`、`cpp/tinyexpr-plusplus`、`javascript/jest-core`），直接损失 4 个 Build 成功任务。Codex rep1 重跑 apt 失败任务后 Build 为 80.0%，比论文基线高 10.0 pp；Codex rep2 与论文相同（70.0%）。Codex rep1 仍有 `javascript/jest-core` 和 `javascript/mitt` 两个 Build 失败。
- **Test**：四个新批次的官方条件 Test 都高于各自论文基线（CC 87.9%→96.9%/97.5%，Codex 89.7%→94.9%/95.8%），但条件分母不同：论文为 9/7 个任务，新批次分别为 6、4、8、7 个任务。CC rep2 还受 `go/alice` 提前终止影响，按完整 30 个测试分母会降到 85.1%。
- **Full**：CC rep1 比论文多 1 个（`mitt` 从 Build 失败变为 Full），CC rep2 与论文相同；Codex 两次都与论文相同，且 Full 集合都是 `go/alice`、`go/gobreaker`。
- **平均 C**：CC 两轮都低于论文同 10 仓库的 3.9550；Codex rep1（3.7948）和 rep2（3.3529）都高于论文的 3.1401。平均 C 的扣分主要来自未生成或 Build 失败任务按 0 分计入。

## 5. CC 与 Codex 互相之间

- **Build 两轮均值**：Codex 75.0% > CC 50.0%，且 rep1（80.0% vs 60.0%）和 rep2（70.0% vs 40.0%）都是 Codex 更高。
- **Full 两轮均值**：CC 25.0% > Codex 20.0%。Codex 两次结果完全相同；CC 两次的 Full 集合不同（rep1 多了 `mitt`，rep2 多了 `go/nanoid`），波动更大。
- **Test 条件均值**：CC 两轮 97.2% > Codex 两轮 95.3%（官方口径），但两边的 Build 成功任务集合和数量都不同（CC 为 6、4 个任务；Codex 为 8、7 个任务），不能只看均值排名。
- **平均 C 两轮均值**：Codex 3.5738 > CC 2.4280；rep1 是 Codex（3.7948）高于 CC（2.9065），rep2 也是 Codex（3.3529）高于 CC（1.9494）。
- **生成覆盖**：CC 两轮都只生成 6/10，Codex 两轮都生成 10/10。Codex rep1 重跑后 Build 为 8/10，剩余失败是 `javascript/jest-core` 和 `javascript/mitt`；Codex rep2 Build 为 7/10，剩余失败是 `go/xid`、`javascript/jest-core`、`javascript/mitt`。
- **结论**：修复 Codex rep1 的 apt 失败后，Codex 在 Build 和平均 C 上两次都高于 CC；CC 在 Full 两轮均值和条件 Test 均值上更高，但 Test 的分母不同。整体上 Codex 更稳定地占优 Build / 平均 C，CC 更占优 Full / 条件 Test；当前只有 2 次重复，仍需扩大重复次数。

## 6. 未生成与 Build 失败原因

| 批次 | 未生成 | Build 失败（生成后） |
|---|---|---|
| CC rep1 | `java/idcenter`、`cpp/graph-cpp`、`cpp/tinyexpr-plusplus`、`javascript/jest-core` | 无（6 个生成任务均 Build 成功） |
| CC rep2 | 同上 4 个任务 | `javascript/mitt` 缺 `chai`；`python/Hybrid_Images` pip 下载超时 |
| Codex rep1 | 无 | `javascript/jest-core` 为 ES module 语法错误；`javascript/mitt` 缺 `chai`。初测的 3 个 apt 镜像失败任务已重跑解决（见第 7 节） |
| Codex rep2 | 无 | `go/xid` 缺 `MarshalText`/`UnmarshalText`；`javascript/jest-core` 为 ES module 语法错误；`javascript/mitt` 缺 `chai` |

## 7. apt 失败重跑（Codex rep1）

- 初测中 `java/idcenter`、`cpp/graph-cpp`、`cpp/tinyexpr-plusplus` 都在 `apt-get` 访问 `mirrors.aliyun.com` 时出现 `Connection failed`，导致 Build 失败、平均 C 为 0。
- 重跑时保留生成输出不变，只重跑这 3 个任务；结果保存在 `evalresults/correctness_only/cli_20260526_sample10_retry/l0_codex_rep1_apt`。

| 任务 | 初测 | 重跑后 | 重跑后 C |
|---|---|---|---|
| java/idcenter | Build 失败（apt） | OK 67/78 ✗ | 4.2949 |
| cpp/graph-cpp | Build 失败（apt） | OK 68/72 ✗ | 4.7222 |
| cpp/tinyexpr-plusplus | Build 失败（apt） | OK 51/53 ✗ | 4.8113 |

- 这 3 个任务重跑后都 Build 成功，但仍有失败测试，因此都未 Full。
- 合并重跑结果后，Codex rep1 为：Build 8/10 = 80.0%、Test 94.9%（8 个 Build 成功任务）、Full 2/10 = 20.0%、平均 C 3.7948。
- 重跑前（仅作记录）：Build 5/10 = 50.0%、Test 96.5%（5 个任务）、Full 2/10 = 20.0%、平均 C 2.4119。
- 原 `l0_codex_rep1/summary.json` 仍保留重跑前数据；本笔记的总表、逐任务表、差异表和方法均值使用合并后的结果。

## 8. 参照与建议

- 论文全量 58 仓库的公开表值：CC L0 为 Build 74.1%、Test 91.0%、Full 22.4%；Codex L0 为 Build 63.8%、Test 88.5%、Full 20.7%。
- 本次的论文同 10 仓库基线是 CC 90.0% / 87.9% / 20.0%，Codex 70.0% / 89.7% / 20.0%；它们和全量 58 仓库的数字并不相同。本次是 10 仓库抽样、每方法 2 次重复、仅正确性的评测，不能直接替代论文全量结果。
- 若要做更严格的论文对照，优先处理/重跑 CC 两轮的 4 个未生成任务、CC rep2 的 `go/alice` 完整测试集口径，以及各臂剩余的构建失败（如 `javascript/jest-core`、`javascript/mitt`、Codex rep2 的 `go/xid`）；旧论文基线中 `Hybrid_Images` 的重复计数和 CC `idcenter` 的 31 vs 78 测试问题也应先统一测试版本。
