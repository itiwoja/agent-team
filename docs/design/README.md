# Makase 設計書 v1.9：使うほど推論が減る／店や組織の業務も支援する
> **3行で**
> 1. 家に置くMakaseが、仕事の経験を成立条件付きのプログラムへ変える。
> 2. 日程調整で検証し、条件を満たす版は自動採用。未知部分だけAIを呼ぶ。
> 3. Linux＋Node＋SQLiteを継承。実行IRと、外部操作を許すKernelは別の役割。
> 4. v1.9：家庭向けは変えずに、店や組織で使う置き方（`organization`）を足す。開発者向けのコーディング支援ではなく、飲食店・小売店などの現場の業務支援。書き込みは Kernel が判定し、必ず人が確認する（[概要](00_overview.md#組織向けv19)）。

## 🧭 判断してほしいこと（全ドキュメントから集約）
v1.9 の 3 件。既存v1.7のキット・判断モデルの実機評価は継続する。
| # | 種類 | 論点 | 対応・詳細 |
|---|---|---|---|
| J-5 | 判断 | 店舗の持ち方：組織の下の単位にする（推奨で仮決め：D-418）か、1 店舗 1 インスタンスか | [ADR-093](adr/ADR-093-store-unit-light-identity.md) |
| J-6 | 判断 | 導入先が契約するクラウドの VM を持ち主が構築・保守する形と、やらないと決めたホスティング版（D-382）の線引き | [ADR-091](adr/ADR-091-single-org-instance-vm.md) |
| J-7 | 判断 | 商用ライセンスの条文と CLA の法務確認を、いつ・誰に頼むか（確認はしていない） | [ADR-092](adr/ADR-092-dual-license.md) |

v1.9 のリスク R-117〜126 は[変更レポート](changes/2026-11-17-enterprise.md#6-リスクと未決事項)。v1.8 から続くもの：
| # | 種類 | 論点 | 対応・詳細 |
|---|---|---|---|
| R-114 | リスク | 有限試験で汎化を証明できない | [適用範囲・ガード・出力契約](04_functional_spec/learning.md) |
| R-115 | リスク | 学習費が節約分を上回る | [学習費込みの評価](11_learning.md#検証と評価) |
| R-116 | リスク | 外部予定が取得後に変わる | [送信直前の再取得](04_functional_spec/learning.md#fr-120) |
既存の判断事項・リスクR-76〜113は[継続する一覧](README-v1.7.md#-判断してほしいこと全ドキュメントから集約)を参照。今回解決済みとは扱わない。

## 全体図（C4 レベル1：コンテキスト）
```mermaid
flowchart LR
 O[持ち主のPC・スマホ] -->|Tailscale等| M[Makase ローカル本体]
 M -->|必要な推論だけ| L[選択したLLM]
 M -->|既存Kernel経由| C[Google カレンダー等]
 M --> H[家の保管庫・Home Assistant]
```
見てほしいところ：既知の処理が増えるほど、LLMへ渡す部分が減る。

## 読む順番
| 目的 | 入口 |
|---|---|
| 今回（v1.9）何を決めたか | [組織向けの変更レポート](changes/2026-11-17-enterprise.md)・[概要](00_overview.md#組織向けv19) |
| 組織向けを追う | [要件](01_requirements.md#組織向けv19) → [ストーリー](02_user_stories.md#組織向けv19) → [ユースケース](03_org.md) → [機能仕様](04_functional_spec/org.md) → [非機能](05_non_functional.md#組織向けv19) → [画面](06_org.md) → [構成](07_architecture.md#組織向けv19) → [DB](08_database/org.md) → [API](09_api/org.md) → [運用](11_operations.md#組織向けorganizationの置き方v19) |
| v1.8 で何を決めたか | [変更レポート](changes/2026-10-26-learning-programs.md) |
| 技術の全体像 | [統合技術仕様](11_learning.md) |
| 要件から追う | [概要・決定ログ・追跡表](00_learning.md) → [要件](01_requirements.md#成長機構v18) → [ストーリー](02_user_stories.md#成長機構v18) → [ユースケース](03_learning.md) |
| 振る舞いを確認 | [機能仕様](04_functional_spec/learning.md) → [性能・評価値](05_non_functional.md#成長機構v18) → [画面](06_learning.md) |
| 構造と契約を確認 | [構成](07_architecture.md#成長機構v18) → [DB](08_database/learning.md) → [API](09_api/learning.md) → [図](10_diagrams/learning.md) |
| 既存機能を確認 | [既存設計の索引](README-v1.7.md#読む順番)・[技術仕様全体](11_tech_spec.md) |

## 主要な設計判断（ADR）
- [ADR-085](adr/ADR-085-learning-ir.md)：制限IRと契約付きの穴。
- [ADR-086](adr/ADR-086-learning-activation.md)：独立した検証ゲートによる自動採用。
- [ADR-087](adr/ADR-087-learning-holes.md)：未知部分の推論と障害・拒否を分離。
- v1.9：[ADR-088](adr/ADR-088-deployment-profile.md) 置き方のプロファイル、[ADR-089](adr/ADR-089-org-identity-roles.md) 身元とロール、[ADR-090](adr/ADR-090-approval-route.md) 承認の経路、[ADR-091](adr/ADR-091-single-org-instance-vm.md) 1 組織 1 インスタンスと VM、[ADR-092](adr/ADR-092-dual-license.md) デュアルライセンス、[ADR-093](adr/ADR-093-store-unit-light-identity.md) 店舗と軽い身元、[ADR-094](adr/ADR-094-inference-endpoint-profile.md) 推論の接続先。
- [既存ADR一覧](README-v1.7.md#主要な設計判断adr)を継承。

## Claude判断で決めたこと（見直してほしいもの）
スキル指定のラベル。今回の担当による委任判断は[D-396〜401](00_learning.md#決定事項ログ)：IR、採用ゲート、穴の契約、数値、DB/API/UI、運用。実測済みではない。
v1.9 の委任判断は D-416・418・420 と D-409・419 の形の部分（[決定事項ログ](00_overview.md#v19-で決めたこと2026-11-17)）：ID と形、店舗の単位と招待リンク、キットを小規模構成に使うこと。
過去の委任判断は[既存一覧](README-v1.7.md#claude判断で決めたこと見直してほしいもの)に保持。

## 最近の変更
- [v1.9：家庭向けと組織向けの両対応](changes/2026-11-17-enterprise.md)
- [v1.8：実行履歴からのプログラム学習](changes/2026-10-26-learning-programs.md)
