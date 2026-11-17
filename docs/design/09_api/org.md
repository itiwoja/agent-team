# 09. 組織向け（organization）のAPI
- 版数：v1.9（2026-11-17） ／ インプット：[FR-123〜135](../04_functional_spec/org.md)、[SCR-036〜041](../06_org.md)

> **3行で**
> 1. ログイン・メンバー・承認の経路と段・監査の出力・保管期間・費用・店舗と招待・推論の接続先の API を足す。
> 2. `household`（家庭向け）では全部 404。
> 3. 入出力は骨組みまで。細部は実装手順書のステップ 10 で決める。

## 🧭 判断してほしいこと
なし。

## 全体図
```mermaid
flowchart LR
 M[メンバー] --> L[API-163・164 ログイン]
 A[管理者] --> U[API-165 メンバー]
 A --> R[API-166 経路]
 P[承認者] --> S[API-167 段の承認]
 A --> O[API-168〜171 監査・保管・費用・秘密]
 A --> T[API-172・173 店舗・招待]
 A --> I[API-174 推論の接続先]
```
見てほしいところ：LLM のツールとしてこれらの API を登録しない。

## 要点
- [共通仕様](#共通仕様)は既存の CSRF・エラーの形を継承。
- [契約](#エンドポイント)はロールで分ける。

## 詳細
### 共通仕様
ベースは `/api/v1`。`organization` では OIDC（FR-125）かパスキー（FR-133）のセッションで認証し、ロールで認可する。書込は Origin と `X-Makase-Request: 1` を必須にする。エラーの形は[共通仕様](README.md#共通仕様)を継承。ロールが足りなければ 403、未ログインは 401、`household` では 404。既存の API は、メンバーの範囲の外の ID を指定されたら 404 か 403 を返す（NFR-103。どちらにするかは実装で決める）。

### エンドポイント
| ID | メソッド・パス | ロール | 中身 | FR / SCR |
|---|---|---|---|---|
| API-163 | GET `/auth/oidc/start`・GET `/auth/oidc/callback` | 未ログイン | 認可コード＋PKCE。成功でセッションを出す | FR-125 / SCR-036 |
| API-164 | GET `/auth/session`・POST `/auth/logout` | 全員 | 自分の身元・ロール・VM の許可 | FR-125 / SCR-036 |
| API-165 | GET `/org/members`・PATCH `/org/members/:memberId` | 管理者 | ロール・VM の許可・停止と再開。TBL-069 | FR-124・130 / SCR-037 |
| API-166 | GET / PUT `/org/approval-routes` | 管理者（GET は監査も） | PUT は新しい版を作る。TBL-071 | FR-126 / SCR-038 |
| API-167 | GET `/org/approval-steps`・POST `/org/approval-steps/:stepId/decide` | 承認者・管理者 | 自分宛ての段の一覧と ○×。本人の操作は 403。TBL-072 | FR-126 / SCR-038 |
| API-168 | GET / PUT `/org/audit-export` | 管理者（GET は監査も） | 出力先・状態・溜まり。TBL-073 | FR-127 / SCR-039 |
| API-169 | GET / PUT `/org/retention` | 管理者（GET は監査も） | 種類ごとの期間と置き場。TBL-074 | FR-128 / SCR-039 |
| API-170 | GET / PUT `/org/budgets`・GET `/org/costs/allocation.csv` | 管理者 | 3 段の上限と月の配賦。TBL-075 | FR-131 / SCR-040 |
| API-171 | GET `/org/secrets-source` | 管理者 | 読み出し元の種類と状態だけ。秘密の値は返さない | FR-129 / SCR-039 |
| API-172 | GET / POST `/org/stores`・PATCH `/org/stores/:storeId` | 管理者 | 店舗の一覧・追加・変更。TBL-076 | FR-132 / SCR-041 |
| API-173 | POST `/org/invites`・DELETE `/org/invites/:inviteId`・POST `/auth/invites/accept` | 管理者（accept は未ログイン） | 招待リンクを出す・取り消す・受けてパスキーを登録する。TBL-077 | FR-133 / SCR-036・041 |
| API-174 | GET / PUT `/org/inference-profile` | 管理者（GET は監査も） | A・B・C の選択。`closed` で A・B は 409。役割ごとのモデルは既存の API-152 | FR-135 / SCR-029 |

### エラーコード
`ORG_PROFILE_DISABLED`（404）、`ORG_ROLE_REQUIRED`（403）、`ORG_SELF_APPROVAL`（403。BR-17）、`ORG_LAST_ADMIN`（409）、`ORG_ROUTE_VERSION_CONFLICT`（409）、`ORG_INVITE_INVALID`（410）、`ORG_INFERENCE_PROFILE_NOT_ALLOWED`（409）。名前は実装で変えてよい。

## このドキュメントで決まったこと
[D-416・418・421](../00_overview.md#決定事項ログ)。
