---
id: DOC-CHANGELOG
title: '文書変更履歴'
status: current
documentVersion: '0.2'
updated: '2026-09-12'
---

# 文書変更履歴

[文書目次](docs/README.md) · [更新ルール](docs/maintenance.md)

## 未リリース

非対話実行を追加した。`run --target`、`up`、`attach`、`wait`、`status`、`logs`、`stop`、`resume`、`retry`、`cleanup plan`、`remove`(借用checkoutは削除しない)、`trust`、`hook`、`doctor`を使える。Coordinatorは状態ディレクトリごとに一つ自動起動し、SQLiteの状態ストアとUnix domain socketの制御通信を使う。`up --herdr`では、Herdrでworktreeを作成し、初期化後にtab・paneを配置してAgentを起動する(Herdr実機では未試験)。Agentの観測値(`idle`・`working`等)を追跡して状態画面に表示する。Herdr連携のRunも`resume`・`retry`でき、配置済みの画面は作り直さない。ログ・状態paneはresume後の新しいAttemptも表示し続ける。プラグイン全体設定`logs`でログの大きさ、世代数、保持日数、総容量を設定できる。TaskRunnerをAttemptごとの別プロセスにし、Coordinatorが異常終了しても実行中のタスクを止めず、再起動後に結果を取り込む。

承認の成立条件(Q13)と粒度(Q09)を決めた。承認にはGitのhook・フィルターの一覧の要約も記録し、一覧が変わったら再承認を求める。イベント経路では既定値のない必須入力を推測せず`needs-input`で保留する。状態ストアは版5になり、版4以前の承認は再承認が必要になる。

`resume`・`retry`の前に、Run開始時からのlockfile等の変更、checkoutの作り直し、設定ファイルの変更、Herdrのpaneの欠損を調べ、確認を求めるようにした(Q15)。端末では`y`で続け、それ以外は`--yes`を使う。lockfile等が変わっていれば成功済みのタスクも実行し直す。状態ストアは版6になる。

プラグイン全体設定に`limits.layout.maxPanesPerWorkspace`(既定値兼安全上限128)を追加し、全tabのpane数の合計を配置前に制限する(Q10)。

Herdr連携のRunは、集計値(`flow_state`・`flow_running`・`flow_failed`・`flow_progress`)をworkspaceのtokenとして変化のたびに報告する。HerdrのSpace sidebar行に`$flow_state`等を書くと表示できる(Q03)。

対話コマンド用の`runner: pty`と、端末として接続する`term`を追加した(Q04、ADR-0008)。キー入力、Ctrl+C、端末サイズの変更が子プロセスへ届き、切り離しても子プロセスは止まらない。Herdr連携では対話タスクのログpaneが端末になる。

Herdrの`validate` actionと`up`の端末画面が、対象workspaceではなくプラグインのディレクトリの設定・checkoutを使っていた不具合を直した。Herdrから起動されたときは、相対パスを`HERDR_PLUGIN_CONTEXT_JSON`の`workspace_cwd`基準で解決する。

`files.copy`の一時ファイルとバックアップを、既存の名前と重ならないよう排他作成するようにした。これまでは固定名を使っていたため、同名の既存ファイルを上書きし、symlinkならcheckout外のファイルへ書き込むおそれがあった。

`execution.maxLiveAgents`を実行時に適用する。これまでは値を検証するだけで、計画したAgentをすべて起動していた。起動するAgentが上限を超えるRunは、外部操作の前に拒否する。

`up --herdr`が作成要求したブランチの記録が残り続け、そのブランチの以後の`worktree.created`・`worktree.opened`イベントを無視していた不具合を直した。作成中の記録は作成要求の応答後に消し、作成したcheckoutはパスとディレクトリ世代で識別する。

`waitFor`の`http`も、`tcp`と同じく`timeoutSeconds`・`intervalMilliseconds`・`consecutiveSuccesses`に`1`以上を求める。これまでは`consecutiveSuccesses: 0`で失敗した確認でもreadyになっていた。`0`を指定した既存の設定は検証で拒否される。

ブランチ名で構成を選ぶ`profiles`と、他のHerdrプラグインのactionを実行して実行記録で完了を確かめる`herdrAction`を追加した(Q08)。`doctor`は同じworktreeイベントに反応する他のプラグインを警告する。

## 文書版0.2 — 2026-09-12

固有の仕様を持たない旧設計書パスの案内と、移管時の一回限りの検査結果を削除した。元資料と移行表は監査用に維持し、誤って整形されていた元資料を記録済みの原本へ復元した。

## 文書版0.2 — 2026-09-11

元の27章と付録を話題別の文書へ分割した。元文書と設定例はハッシュ付きで保存し、移行先を記録した。

アーキテクチャ、機能一覧、ディレクトリ構成を独立させた。仕様、操作手順、設計判断、未決事項を分け、各文書の役割と更新先を目次に記載した。

機能ID F01〜F18、受け入れ試験T01〜T32、未決事項Q01〜Q15、ADR-0001〜0005を相互参照できるようにした。T01〜T32の期待結果は変更していない。Q11〜Q15は入力形式等の未記載部分を管理するために今回追加した。

設定例の編集元を`examples/workflow.yaml`にまとめた。実装予定のRustファイルと、この配布物に存在する文書をディレクトリ構成で区別した。プラグインの機能追加や実装完了を記録する変更ではない。

## 文書版0.1から移管した変更履歴

<a id="source-26"></a>

## これまでの案から変更した点

前回の構成案にあった`serde_yaml`は、保守終了のため採用候補から外した。[S5](docs/reference/sources.md#s5)

worktree作成後に初期化し、その後でHerdr workspaceを作るという説明は修正した。Herdrの通常経路ではworkspaceが先に存在するため、初期化後に追加するのは主に管理用タブとペインである。[S1](docs/reference/sources.md#s1)

通常コマンドの状態が、そのままHerdrのAgentsサイドバーに表示されるとは扱わない。プラグインのTask状態、Agent観測状態、表示機能を分けた。

長時間タスクと再開を扱うため、Herdr hookへ処理を直接詰め込む案から、CoordinatorとTaskRunnerを持つ構成へ変更した。また、タスクの起動成功、準備完了、終了成功を異なる条件として定義した。

## 今後の記載

変更日、影響する文書ID、仕様上の変更、関連ADR、互換性、検査結果を記録する。表記修正だけの変更と、挙動を変える変更を区別する。

## 関連文書

[移行表](docs/meta/source-map.md)
