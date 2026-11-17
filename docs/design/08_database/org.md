# 08. 組織向け（organization）のDB
- 版数：v1.9（2026-11-17） ／ インプット：[FR-123〜135](../04_functional_spec/org.md)

> **3行で**
> 1. `deployment.profile = organization` のときだけ、メンバー・セッション・承認の経路と段・監査の送り待ち・保管期間・費用の上限・店舗・招待の表を足す。
> 2. `household`（家庭向け）の表は変えない方向。ただし既存の表に「誰の」を足す形は未決。
> 3. 列は骨組みまで。型と索引の細部は実装手順書のステップ 10 で決める。

## 🧭 判断してほしいこと
なし。未決は[下](#移行と未決)に残す。

## 全体図
```mermaid
erDiagram
 members ||--o{ org_sessions : logs_in
 members ||--o{ approval_steps : decides
 approval_routes ||--o{ approval_steps : follows
 members ||--o{ org_budgets : limited_by
 stores ||--o{ members : has
 members ||--o{ member_invites : issues
```
見てほしいところ：承認の段は、既存の確認（`browser_checks` など）に 1 対多でぶら下がる。

## 要点
- [定義](#テーブル定義)は骨組み。
- [移行](#移行と未決)は `household` → `organization` の 1 方向。

## 詳細
### 共通規約
既存[DB方針](README.md#方針)を継承。id は UUIDv7 TEXT PK、日時は ISO 8601 UTC TEXT、金額はマイクロドル INTEGER。9 表とも `id`・`created_at` を持つ。

### テーブル定義
| ID・表 | 主な列 | メモ |
|---|---|---|
| TBL-069 `members`〔FR-124〕 | oidc_subject、email、display_name、department?、roles_json、vm_allowed INTEGER DEFAULT 0、status（active / suspended）、updated_at | UNIQUE(oidc_subject)。管理者が 0 人になる更新はアプリ側で断る |
| TBL-070 `org_sessions`〔FR-125〕 | member_id FK members.id、expires_at、revoked_at?、last_checked_at | メンバーを止めたら全部を失効 |
| TBL-071 `approval_routes`〔FR-126〕 | version INTEGER、routes_json（区分ごとの段と宛先）、created_by FK members.id | UNIQUE(version)。追記だけ |
| TBL-072 `approval_steps`〔FR-126〕 | check_kind、check_id、route_version、step_no、assignee_role?、assignee_member_id?、status（pending / approved / rejected / expired）、decided_by? FK members.id、decided_at? | UNIQUE(check_kind,check_id,step_no)。decided_by は頼んだ本人と別（BR-17） |
| TBL-073 `audit_outbox`〔FR-127〕 | source（audit / egress / anchor）、source_id、status（pending / sent）、attempts、sent_at? | UNIQUE(source,source_id)。追記の順に送る |
| TBL-074 `retention_policies`〔FR-128〕 | data_kind、retain_days?（NULL は無期限）、updated_by FK members.id、updated_at | UNIQUE(data_kind) |
| TBL-075 `org_budgets`〔FR-131〕 | scope（org / department / member）、scope_key、period（day / month）、limit_microusd、updated_at | UNIQUE(scope,scope_key,period)。department は店舗でもよい |
| TBL-076 `stores`〔FR-132〕 | name、status（active / closed）、updated_at | 最低 1 行。メンバーとの対応（複数の店舗に属せる）の持ち方は実装で決める |
| TBL-077 `member_invites`〔FR-133〕 | token_hash、roles_json、store_id? FK stores.id、issued_by FK members.id、expires_at、used_at?、revoked_at? | UNIQUE(token_hash)。1 回限り。リンクの原文は保存しない |

メンバーのパスキーは、今の持ち主のパスキーの表（D-358）にメンバーの列を足すか別の表にするかを実装で決める。推論の接続先プロファイル（FR-135）は表を足さず、既存の設定の表とモデルの表（`llm_models`）に持つ。台帳（`egress_events`）への残し方は既存の列で足りるか実装で確かめる。

### 移行と未決
- [ADR-075](../adr/ADR-075-team-sharing-proposal.md) が挙げた「`workspace` を `members` と分ける・`boxes` にメンバーの列・二人目の確認」を、`organization` の移行として行う。チャット・記憶・タスク・成果物・`usage_records`・VM の世代に、持ち主のメンバーを指す列を足す。
- 未決：`household` と `organization` で DB の形を同じにするか。同じにすると `household` にも使わない列が載る。別にすると移行と試験が 2 通りになる。決まるまで `household` の表は変えない。
- 未決：記憶・パック・ルーチン・webhook・学習プログラムを、メンバーごとにするか組織で共有するか。
- 保持：監査ログは決まるまで無期限（R-123）。ほかは TBL-074 に従う。

## このドキュメントで決まったこと
[D-416・418](../00_overview.md#決定事項ログ)。
