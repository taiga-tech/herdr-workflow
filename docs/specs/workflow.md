---
id: SPEC-WORKFLOW
title: 'DAGとスケジューラ'
status: draft
documentVersion: '0.2'
updated: '2026-11-05'
---

# DAGとスケジューラ

[文書目次](../README.md) · [更新ルール](../maintenance.md)

> statusは`draft`です。実装済みとして扱う範囲は、コードと試験結果で確認します。

この文書の管理対象：依存条件、初期化境界、並行実行、失敗伝播。

<a id="source-07"></a>

## DAGとスケジューラ

### 依存条件

| 条件        | 成立する状態                                                             | 主な用途                                           |
| ----------- | ------------------------------------------------------------------------ | -------------------------------------------------- |
| `succeeded` | commandのjobが終了コード0で終了                                          | install後のコード生成                              |
| `ready`     | serviceが生存し、readinessを満たす。AgentではHerdrの起動準備確認を満たす | サーバー起動後のE2E                                |
| `started`   | Attemptのプロセス起動を確認済み                                          | 起動だけで足りる補助処理。設定で明示した場合に限る |

依存条件の省略は認めない。serviceやAgentへ`succeeded`を指定する、jobへ`ready`を指定する等、通常は満たせない指定を検証時に拒否する。`started`はタスク種別を問わず指定できる。Agentの`idle`や`done`を、プログラムの終了コード0と同じ意味では使わない。

`ready`はTaskの実行状態が`running`かつreadinessが`ready`の場合だけ成立する。終了・停止・状態不明のTaskに古いreadinessが残っていても成立しない。

起動失敗(`LaunchFailed`)と起動未確認の結果(`Unknown`)は`started`を満たさない。

依存先が複数ある場合はAND条件とする。OR条件と動的なタスク追加は初期版で扱わない。

### 初期化と画面構築の順序

`bootstrap.targets`に指定したjobと、その依存先を初期化対象とする。初期化の中にserviceやAgentを含めない。

内部の実行計画には、worktree準備、ファイルコピー、レイアウト作成も名前付きの操作ノードとして含める。利用者は`plan --json`で、設定から補われた依存関係も確認できる。

```text
@worktree.ensure
       |
@files.copy
       |
toolchain -> dependencies -> generate
                                  |
                            @layout.create
                              /          \
                           server      developer
                             |
                       HTTP ready確認
                             |
                            tests
```

初期化対象ではないタスクは、初期化成功と画面構築の完了後に開始する。単独CLIのheadless実行では画面ノードを省き、Agentとpane依存タスクを含む計画は拒否する。`run --target`は対象とその依存先、初期化対象を実行対象とし、イベント経路の自動受付は初期化対象だけを実行する。

### 並行実行

jobの同時実行数、常駐service数、Agent数は別々に制限する。常駐serviceがjob用の枠を保持し続け、後続のテストが起動できなくなる状態を避ける。

Agentは`idle`・`done`を観測しても成功にならず、枠が空くことを判定できない。そのため、Runが起動するAgentの数が`execution.maxLiveAgents`を超える場合は、空きを待たせず、worktree作成などの外部操作の前にRunを拒否する。

実行可能タスクの選択はTask ID順を既定とし、同じ計画で起動順の説明が変わらないようにする。開始前にはcheckout単位と利用リソース単位のロックも確認する。

プラグインが自動投入する、同じcheckoutへ書き込むAgentの作業やコード生成処理の並行実行は、設定者が共有書き込みを許可した場合に限る。利用者の手動操作まで排他制御できるとは扱わない。複数の独立した実装作業には別Runと別worktreeを使う。

### 失敗とキャンセル

初期化が失敗した場合は、レイアウトの追加と後続タスクの起動を行わない。worktreeと失敗ログは残す。

通常タスクの既定動作は`stop-dependents`とする。未起動の依存タスクを`skipped`にし、実行中の依存タスクには`onDependencyLost`を適用する。独立したタスクの扱いは実行計画に明示する。

停止処理は依存の逆順で行う。テストを止めた後にサーバーを止める等、利用側を先に停止する。自動再試行は既定で0回とし、明示設定したタスクだけを再試行する。

<a id="retry"></a>

### 自動再試行

自動再試行の対象は`lifecycle: job`のcommandタスクに限る。serviceとAgentは自動で再起動しない。キーは[設定](../reference/configuration.md#q11-keys)の`retry`と`execution.retries`で指定する。

| Attemptの結果                            | 再試行 |
| ---------------------------------------- | ------ |
| 終了コードが0以外                        | する   |
| `timeoutSeconds`の期限切れによる停止     | する   |
| 起動失敗(`LaunchFailed`)                 | しない |
| 状態不明(`Unknown`)                      | しない |
| 利用者の停止要求、依存先の喪失による停止 | しない |
| 外部からの信号による終了                 | しない |

再試行は`delaySeconds`待ってから新しいAttemptとして起動し、総Attempt数が`maxAttempts`に達したら最後の結果でTaskを確定する。待機中に停止要求やRunの取消があれば再試行しない。依存側は最終結果だけを見て判定し、途中の失敗では`stop-dependents`を適用しない。手動の`retry`コマンドはこの回数に含めない。

## 関連文書

[設定](../reference/configuration.md) / [状態モデル](state-model.md) / [受け入れ試験](../testing/acceptance.md)
