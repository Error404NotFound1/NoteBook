# Snappy GoogleTest 暂缓评测的 40 项任务

这 40 项都是 `cpp/snappy` 中的 L3 任务，原始 `task_scope_rerun` 行覆盖率为空。本轮先处理其余 286 项 GoogleTest / GoogleMock 任务。表中的路径相对于 `datasets/cpp/snappy/src/`，行号取自任务挖空范围。

| 暂缓原因 | 数量 |
| --- | ---: |
| Windows 专用 | 22 |
| 类声明 | 7 |
| 编译期计算 | 1 |
| 模板未实例化 | 1 |
| 可选 RE2 依赖 | 1 |
| Simple Regex 构建 | 5 |
| Darwin 专用实现 | 1 |
| 弃用 API 开关 | 2 |
| 合计 | 40 |

## Windows 专用

当前 Linux 评测镜像不会编译目标实现。

| 序号 | 任务 ID | 文件和行号 | 其他环境的行覆盖率 |
| ---: | --- | --- | ---: |
| 1 | `cpp/snappy/L3_gtest-death-test__AssumeRole` | `third_party/googletest/googletest/src/gtest-death-test.cc:726–809` | — |
| 2 | `cpp/snappy/L3_gtest-death-test__GetStatusFileDescriptor` | `third_party/googletest/googletest/src/gtest-death-test.cc:1506–1560` | — |
| 3 | `cpp/snappy/L3_gtest-death-test__Wait` | `third_party/googletest/googletest/src/gtest-death-test.cc:684–719` | — |
| 4 | `cpp/snappy/L3_gtest-port__AutoHandle` | `third_party/googletest/googletest/include/gtest/internal/gtest-port.h:1191–1217` | — |
| 5 | `cpp/snappy/L3_gtest-port__CreateThread` | `third_party/googletest/googletest/src/gtest-port.cc:425–441` | — |
| 6 | `cpp/snappy/L3_gtest-port__GetValueOnCurrentThread` | `third_party/googletest/googletest/src/gtest-port.cc:491–521` | — |
| 7 | `cpp/snappy/L3_gtest-port__Mutex` | `third_party/googletest/googletest/include/gtest/internal/gtest-port.h:1369–1409` | — |
| 8 | `cpp/snappy/L3_gtest-port__OnThreadExit` | `third_party/googletest/googletest/src/gtest-port.cc:550–573` | — |
| 9 | `cpp/snappy/L3_gtest-port__OnThreadLocalDestroyed` | `third_party/googletest/googletest/src/gtest-port.cc:524–548` | — |
| 10 | `cpp/snappy/L3_gtest-port__Reset` | `third_party/googletest/googletest/src/gtest-port.cc:279–291` | — |
| 11 | `cpp/snappy/L3_gtest-port__StartWatcherThreadFor` | `third_party/googletest/googletest/src/gtest-port.cc:588–611` | — |
| 12 | `cpp/snappy/L3_gtest-port__ThreadLocalRegistry` | `third_party/googletest/googletest/include/gtest/internal/gtest-port.h:1466–1476` | — |
| 13 | `cpp/snappy/L3_gtest-port__ThreadSafeLazyInit` | `third_party/googletest/googletest/src/gtest-port.cc:376–418` | — |
| 14 | `cpp/snappy/L3_gtest-port__ThreadWithParamBase` | `third_party/googletest/googletest/include/gtest/internal/gtest-port.h:1478–1494` | — |
| 15 | `cpp/snappy/L3_gtest__AnsiToUtf16` | `third_party/googletest/googletest/src/gtest.cc:1172–1181` | — |
| 16 | `cpp/snappy/L3_gtest__GTestShouldProcessSEH` | `third_party/googletest/googletest/src/gtest.cc:860–881` | — |
| 17 | `cpp/snappy/L3_gtest__GetBitOffset` | `third_party/googletest/googletest/src/gtest.cc:3175–3184` | — |
| 18 | `cpp/snappy/L3_gtest__GetColorAttribute` | `third_party/googletest/googletest/src/gtest.cc:3162–3173` | — |
| 19 | `cpp/snappy/L3_gtest__GetNewColor` | `third_party/googletest/googletest/src/gtest.cc:3186–3204` | — |
| 20 | `cpp/snappy/L3_gtest__HRESULTFailureHelper` | `third_party/googletest/googletest/src/gtest.cc:1875–1910` | — |
| 21 | `cpp/snappy/L3_gtest__Utf16ToAnsi` | `third_party/googletest/googletest/src/gtest.cc:1187–1196` | — |
| 22 | `cpp/snappy/L3_gtest____except` | `third_party/googletest/googletest/src/gtest.cc:2608–2618` | — |

## 类声明

挖空范围是类声明，运行时方法实现在其他位置。

| 序号 | 任务 ID | 文件和行号 | 其他环境的行覆盖率 |
| ---: | --- | --- | ---: |
| 23 | `cpp/snappy/L3_gmock-spec-builders__InSequence` | `third_party/googletest/googlemock/include/gmock/gmock-spec-builders.h:650–660` | — |
| 24 | `cpp/snappy/L3_gmock-spec-builders__Mock` | `third_party/googletest/googlemock/include/gmock/gmock-spec-builders.h:361–460` | — |
| 25 | `cpp/snappy/L3_gmock-spec-builders__UntypedFunctionMockerBase` | `third_party/googletest/googlemock/include/gmock/gmock-spec-builders.h:140–233` | — |
| 26 | `cpp/snappy/L3_gtest-death-test__ExitedWithCode` | `third_party/googletest/googletest/include/gtest/gtest-death-test.h:195–204` | — |
| 27 | `cpp/snappy/L3_gtest-internal-inl__UnitTestOptions` | `third_party/googletest/googletest/src/gtest-internal-inl.h:367–398` | — |
| 28 | `cpp/snappy/L3_gtest-spi__ScopedFakeTestPartResultReporter` | `third_party/googletest/googletest/include/gtest/gtest-spi.h:55–94` | — |
| 29 | `cpp/snappy/L3_gtest-spi__SingleFailureChecker` | `third_party/googletest/googletest/include/gtest/gtest-spi.h:103–117` | — |

## 编译期计算

现有测试通过编译期断言执行校验，目标范围没有运行时行覆盖率。

| 序号 | 任务 ID | 文件和行号 | 其他环境的行覆盖率 |
| ---: | --- | --- | ---: |
| 30 | `cpp/snappy/L3_gmock-function-mocker__ValidateSpec` | `third_party/googletest/googlemock/include/gmock/gmock-function-mocker.h:88–99` | — |

## 模板未实例化

当前套件没有实例化这个模板。

| 序号 | 任务 ID | 文件和行号 | 其他环境的行覆盖率 |
| ---: | --- | --- | ---: |
| 31 | `cpp/snappy/L3_gtest-port__DownCast_` | `third_party/googletest/googletest/include/gtest/internal/gtest-port.h:1113–1130` | — |

## 可选 RE2 依赖

目标需要 Abseil 和 RE2 构建配置，补测未通过依赖兼容性检查。

| 序号 | 任务 ID | 文件和行号 | 其他环境的行覆盖率 |
| ---: | --- | --- | ---: |
| 32 | `cpp/snappy/L3_gtest-port__RE` | `third_party/googletest/googletest/include/gtest/internal/gtest-port.h:889–907` | — |

## Simple Regex 构建

Darwin 上禁用 POSIX Regex 后，GoogleTest 自测实测 100%。

| 序号 | 任务 ID | 文件和行号 | 其他环境的行覆盖率 |
| ---: | --- | --- | ---: |
| 33 | `cpp/snappy/L3_gtest-port__AtomMatchesChar` | `third_party/googletest/googletest/src/gtest-port.cc:750–780` | 100% |
| 34 | `cpp/snappy/L3_gtest-port__MatchRegexAnywhere` | `third_party/googletest/googletest/src/gtest-port.cc:909–919` | 100% |
| 35 | `cpp/snappy/L3_gtest-port__MatchRegexAtHead` | `third_party/googletest/googletest/src/gtest-port.cc:875–899` | 100% |
| 36 | `cpp/snappy/L3_gtest-port__MatchRepetitionAndRegexAtHead` | `third_party/googletest/googletest/src/gtest-port.cc:852–870` | 100% |
| 37 | `cpp/snappy/L3_gtest-port__ValidateRegex` | `third_party/googletest/googletest/src/gtest-port.cc:791–842` | 100% |

## Darwin 专用实现

目标是 `GetThreadCount` 的 Darwin 实现，GoogleTest 自测实测 84.6%。

| 序号 | 任务 ID | 文件和行号 | 其他环境的行覆盖率 |
| ---: | --- | --- | ---: |
| 38 | `cpp/snappy/L3_gtest-port__GetThreadCount` | `third_party/googletest/googletest/src/gtest-port.cc:118–132` | 84.6% |

## 弃用 API 开关

Darwin 上启用 `GTEST_REMOVE_LEGACY_TEST_CASEAPI_` 后，Snappy 自测可以执行这些回调。

| 序号 | 任务 ID | 文件和行号 | 其他环境的行覆盖率 |
| ---: | --- | --- | ---: |
| 39 | `cpp/snappy/L3_gtest__OnTestSuiteEnd` | `third_party/googletest/googletest/src/gtest.cc:3513–3522` | 100% |
| 40 | `cpp/snappy/L3_gtest__OnTestSuiteStart` | `third_party/googletest/googletest/src/gtest.cc:3437–3448` | 83.3% |
