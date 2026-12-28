# ContractRoll Studio — v1.0.0 正式配布版

[正式ZIPを入手](ContractRollStudio-v1.0.0.zip) · [SHA-256](ContractRollStudio-v1.0.0.zip.sha256)

[English](README.en.md) · [MIT](LICENSE)

**イベント契約の変更を、実環境に触れず切替手順と反例で検討する。** 小さな独立開発チームの設計レビュー用ローカル作業台です。新版の送信者と旧版の受信者が混在し、旧イベントも残る場合、「目標版同士の互換」は切替中の互換を意味しません。ContractRollは宣言した有限イベント集合に限り、版混在・残留・条件付き排出操作を考慮した最少手順、具体的な拒否イベント、全レビュー・再検証可能な証拠を作ります。

**正式配布版 v1.0.0。実ブラウザ受入ゲート合格。** 開発ZIPの同一実装・同一試験コードで [公式無料標準GitHub Actions](https://github.com/Masanori-Spec/contract-roll-studio/actions/runs/52296619109)（commit 05ed569e288f235abfd7da917d31aff43cbda976、job 161732906196）を実行・成功確認しました。正式版は版情報・文書・証跡・配布ZIP選択workflowのみ変更し、実装・試験・検証ツールはバイト同一。正式ZIP名での公開後CIは再実行が必要（未実行）。スクリーンショット目視、物理端末、他ブラウザ、スクリーンリーダー手動検証は未実施です。

## 起動

Python 3.10+ とブラウザ（試験にはNode 20+）。実行時の外部依存・アカウント・APIキー・実環境・通信先なし。

    python3 tools/serve.py

http://127.0.0.1:8768/ を開きます。file:// は非対応。日本語既定、右上で英語切替。ブラウザプロファイル・origin内に保存されます。

## 3サービスの合成シナリオ

1. 概要で「現在の作業を置換することを理解した」にチェックして閉塞デモを読み込む。架空の抽象タイルを出す render、 catalog indexer (index)、gallery UI (gallery)、2トピック、4イベント。旧版は旧イベントを受信できますが、index新版は新renderイベントしか受信できず、旧版の送受信が同時に終わらないため閉塞します。
2. 基準版比較で現状を保存。切替計画の拒否経路から、どの版のどのフィールドが失敗したか確認。診断JSONは閉塞時も保存できます。
3. 契約 → index → next。必須フィールドを kind=tile と size=small|large（各1行）、任意フィールドに layout=grid。追加フィールド許可はOFF。旧イベントも新版で受信できるよう変更し保存。選択サービスの受信行列で旧/新ごとのイベント可否を確認します。
4. 切替計画 → モデル上SAFE。最短8動作：
   begin:gallery → finish:gallery → begin:index → finish:index → begin:render → drain:indexed → finish:render → drain:rendered。残留イベント種が明示されます。開始/完了だけでなく、廃止した旧イベントが一切残らないと外部で確認できたときのみ drain 条件が成立します。
5. 手動リハーサルで begin:render を最初に選び、旧indexで拒否されることを確認。排出許可を一方OFFにすると完了条件は満たせないことも検査できます。基準との差は index の契約変更、BLOCKED→SAFE、手順変更です。
6. レビュー・引渡しで開始状態を含む9手順に理由を付けてレビュー。全手順が現モデルのhashに結びつくとレビュー済JSONを保存可能。別実装で照合：

       python3 tools/verify_packet.py examples/safe-reviewed.json

   実環境の実行許可・テスト合格・排出確認済みを意味しません。提供されたモデルの再構築結果が同じであることを意味します。
7. 設定・保存・復元で完全バックアップ、明示的な置換復元、直前版復帰。完全宣言JSONの編集で新規イベント、サービス、購読を追加/削除できます。参照不一致・重複key・範囲外はHOLD。モデル編集は以前のレビューを保守的にstaleにし、監査に前後のhashを残します。

## 技術と証明範囲

- 外部サービスに接続しない完全有限モデル。各イベントは一意ID、topic、静的な記号値の平坦ペイロード。各サービスの旧/新版は全送信イベントID・同一購読先の受信ルールを宣言。必要/任意の記号集合と未知フィールド可否を検証します。完全なJSON Schema/Pact仕様ではありません。
- サービスの状態は旧→混在→新。混在中は両版が送信可能かつ各購読先メッセージを受信し得ると保守的に仮定。実際のイベント発生確率・順序・個数・TTL・処理副作用・再送・CDC・時刻をモデル化しません。
- 各状態の保たれたイベント種集合、現送信、受信版の全組合せに対し拒否を検査。非残留topicは現送信のみ。残留topicは開始残留およびそれまでに送信可能となった種を保持。明示の許可がある排出確認でのみ、現送信に含まれない過去種を取り除けます。排出を実行せず、残っていないことを計測しません。
- 開始状態と各遷移先が拒否なしの場合だけ探索。目標は全サービス新、残留が新送信のみ。幅優先探索によりこの有限グラフでの最少動作数（同数時は動作文字列の辞書順）、状態重複除外。完了までの安全経路がないと完全探索で確認できればBLOCKED、上限到達はINCONCLUSIVE。実際の旧新移行が不可能という意味ではありません。
- 拒否経路の先頭24種を現在版、イベント、受信版、項目、出所、具体的payload付きで表示（全拒否数とは別）。手動リハーサルは任意順を試し最初の拒否で停止、未保存の一時操作です。
- 基準は完全な旧宣言1つ。差分はID別宣言全体と探索結果、監査は保存操作+モデル変更前後SHA。レビューは宣言SHA・計画・手順状態hashに結びつきます。同じ宣言への厳密な復帰で以前のhashが再一致することがあります。全履歴のモデル本文を保存する版管理システムではありません。
- 完全診断/レビュー済JSONをJavaScriptと独立Python set-state BFSで再構築。SHAは内容一致の証拠、署名・著者認証・暗号化・モデルの実世界妥当性ではありません。全宣言・反例・理由が残るため秘匿除去用ではありません。
- IndexedDBの単一readwrite txで現在+直前のsnapshotとSHAを保持、prior-hash競合で別タブの変更を黙って上書きしない。未保存版をバックアップして再読込。保存障害時にメモリ運用/バックアップを表示。ローカルデータ消去や容量不足による喪失は防げません。

## 合格済み検証実績（開発ZIPと同一の実装・試験）

- Node31テスト: 混在/残留/排出必要性、開始失敗、手動拒否、探索上限、厳格入力、stale、保存競合、日英7画面×閉塞/安全/レビュー済み仮想DOMラベル/重複ID。
- Python独立set/tuple BFSと68合成packetを比較し、SAFE22・BLOCKED46、4,825候補状態、20,273遷移、247手順一致（診断63/レビュー済5）。整合した証明書のhashを更新しても分析内容の変更は拒否。固定時刻の合成例は生成2回でbyte一致。
- 7サービス4トピック、4000状態/18600遷移、最少18動作（開始・完了計14+drain4）、Python独立照合。Node実測は探索48ms、packet88ms、25,824B（端末/入力依存）。
- HTTP16ファイルexact bytes、厳格CSP/Referrer/DNS/Content-Type。実Chromium 151.0.7922.34（検証済開発ZIP）で10チェック合格。契約修正、閉塞基準、条件付き残留/drainと手動リハ、厳格全宣言、全9レビュー・実ダウンロード・独立Python再構築/改変拒否、stale、実IndexedDB復元/2タブ競合、56幅/言語/画面、14アクセシブル名称・表キーボード操作、実4000状態/18600遷移/18動作packetの独立照合（24/37ms実測、25,824B）、外部試行/送信・ページエラー0。時間は機器/入力に依存。実測証跡 (ZIP: ContractRollStudio/docs/evidence/browser-e2e-verified.json)。

    node --test tests/*.test.js
    python3 tools/check_independent.py
    python3 tools/verify_packet.py examples/blocked.json examples/safe-unreviewed.json examples/safe-reviewed.json
    python3 tools/check_http.py

実ブラウザ（既にインストールされた公式実行ファイルで）：

    CONTRACTROLL_CHROMIUM=/path/to/chromium python3 tests/browser_e2e.py --out /tmp/contractroll-browser-result

[公式標準無料CI](.github/workflows/browser-ci.yml)は公開repoのみ・Ubuntu 24.04・contents:read・20分・no cache/artifact/paid runner、固定ZIP名+SHA sidecar+全manifestを照合後実行。正式ZIP名での公開後再実行を予定。

## 制約

合成非個人・非機微の記号データのみ。実サービス、資格情報、実ユーザー/顧客データ、医療/金融/物理制御、安全用途なし。最大4topics・20events・7services、1イベント12field・値はASCII記号48文字まで、受信条件12field・各16値、15,000安全候補状態/180,000検査遷移・反例24種・監査2,000件、全宣言JSON 128KiB、バックアップ4MiB、引渡し8MiB。値の推定・型変換、任意コード・スキーマ正規表現、複数段階で異なる中間版、原子的複数切替、ロールバック、デプロイ実行、broker API、実契約データ検証、実運用認証やセキュリティ検査などは対象外。見落としたイベント/受信者があると結果は変わります。実運用の判断には別途実テストと現場での確認が必要です。

Pact/Confluent等一次資料と差分 (ZIP: ContractRollStudio/docs/PRIMARY-SOURCES.md) · アーキテクチャ (ZIP: ContractRollStudio/docs/ARCHITECTURE.md) · 実機受入計画 (ZIP: ContractRollStudio/docs/CI-BROWSER-GATE.md) · 閉塞合成例 (ZIP: ContractRollStudio/examples/blocked.json) · レビュー済合成例 (ZIP: ContractRollStudio/examples/safe-reviewed.json)
