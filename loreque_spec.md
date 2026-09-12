# ロレクエ管理ツール（2期生）引き継ぎ仕様書
> Claude Code への引き継ぎ用。このファイルを最初に読み込んでください。

---

## プロジェクト概要

**ロレクエ** = ロレックス抽選代行コミュニティ **2期生専用** の管理ツール。
1期生用「ロレポチ」（`/Users/ishibashinoriko/Desktop/ロレポチ/`、ahaha48.github.io/lorepochi/）のフォーク。
1期生ツールはそのまま並行稼働中。**ロレクエから1期生のデータ・ファイルには一切触れない。**

- `index.html` — シングルファイルHTML + Supabase（Google OAuth認証）
- 同じ Supabase プロジェクトを使用するが、テーブルは **`lq_` プレフィックス付きの専用テーブル**で完全分離

## 1期生（ロレポチ）との違い

| 項目 | 1期生（ロレポチ） | 2期生（ロレクエ） |
|---|---|---|
| 名称 | ロレポチ | ロレクエ |
| メンバー | 310名（既存） | **0名スタート**。LINE追加の度に「メンバー管理 → ＋メンバー追加」で登録 |
| 報酬の支払い | 月末締めで支払い | **当選時にまとめて支払い（ストック制）** |
| Supabaseテーブル | members, weekly_inputs, ... | lq_members, lq_weekly_inputs, ... + **lq_reward_payments（新規）** |
| localStorage キー | lorepochi_v4 | loreque_v1 |

報酬発生条件そのものは1期生と同じ：**申込SS（5店舗）+ 結果SS が揃った週 = ¥1,000**（結果SS✓かつ当選なし）。

## ストック報酬の仕様（2期生の新機能）

```
累積報酬 = 報酬発生週の数 × ¥1,000
  ・報酬発生週 = result_ss=true かつ won_date なし の週
  ・対象: 未当選の方（初当選〔同行補助モードを除く〕より前の週）
          または no_purchase=true の方（全期間）
  ・累積は過去実績から算出 → 当選してステータスが変わっても発生済み分は消えない

支払済 = lq_reward_payments のその方の amount 合計
ストック残 = 累積報酬 − 支払済
```

- **当選したら**: 当選登録モーダルにストック残高が表示される → 当選登録後、「報酬ストック管理」ページの「💴 支払い登録」でまとめて支払いを記録
- 支払い登録: 金額（デフォルト=ストック残全額・編集可）、支払日、備考
- 支払い取消: 支払い履歴の「取消」ボタン → レコード削除でストック残に戻る
- 表示場所: ダッシュボード（未払いストック合計）／週次入力行（💰ストック¥X）／メンバー一覧（ストック残・支払済列）／報酬ストック管理ページ

### PAYMENTS データ構造
```javascript
PAYMENTS[]  // 報酬支払い記録
{
  id,         // 連番（Math.max(既存)+1 で採番）
  member_id,
  amount,     // 円
  paid_date,  // YYYYMMDD
  note
}
```

## 加入区分（追加募集で入った人の識別）

2期生の追加募集（2026-09-13 開始）で入った方を、既存の2期生と区別するための仕組み。

`lq_members` に2列を持つ。

| 列 | 型 | 意味 |
|---|---|---|
| `is_additional` | `BOOLEAN NOT NULL DEFAULT FALSE` | true=追加募集で加入 / false=既存メンバー |
| `joined_date` | `TEXT` | 加入日 YYYYMMDD |

- **列を追加してから HTML を公開する。** 逆順だと、メンバー保存が未知の列を含む upsert になり失敗する。追記用の ALTER と確認用 SELECT は `loreque_schema.sql` の「既存環境への後追い追加」節にある。
- 既存メンバーは `NOT NULL DEFAULT FALSE` によって自動的に「既存」側で埋まる。既存データの UPDATE は不要。
- メンバー追加モーダルのチェック「🆕 追加募集で加入」は**既定ON**。募集期間中の付け忘れを防ぐため、`openAddMember()` で毎回 true に戻し、加入日も `today()` を入れ直す（タブを開いたまま日付が変わる運用のため、読み込み時の一度きりにはしない）。
- 加入区分の切り替えはメンバー編集モーダルで行う。
- 冒険者リストは名前の横に「🆕 追加」バッジを出し、フィルタpillに `additional` と `existing` を持つ。`partyMatch` は未知のキーに undefined を返すため、`PARTY_DEFS` にキーを足すときは必ず分岐も足す。
- セグメント抽出はAND条件セレクト `sf-join` を主役にする。ワンタップpill（`join_additional` / `join_existing`）は `applyPreset` には流さず専用の `applyJoinPill()` を呼び、`_segCustomFn` を null に戻してから `sf-join` を立てる。`applyPreset` と `resetSegFilters` のクリア対象リストには `sf-join` を含める（含め忘れると前の加入区分が残り、抽出結果が静かに狂う）。
- メンバーCSVとセグメントCSVに「加入区分」「加入日」の列が入る。

### 公開時の注意（版番号ガードは片方向）

`APP_VERSION` は上げ続ける。DB側の `__guard__` 行が画面側の版番号より大きいと `liveData=false` になって保存が止まり、**値を下げる経路はコードにもUIにも無い**。そのため公開後の切り戻しは `git revert` ではなく、変更を打ち消した内容を新しい版番号で公開する（前に進めて直す）。やむを得ず revert する場合は、push と同時に下記を実行する。実行までツールは全タブで保存できない。

```sql
UPDATE lq_app_config SET cur_month = <戻したい版番号> WHERE key = '__guard__';
```

その他のデータ構造（MEMBERS / WEEKLY / WIN_HISTORY / PURCHASE / STORE_PURCHASES）と
ビジネスルール（水曜発表・30日アクティブ判定・6ヶ月購入制限・同行補助モード・セグメント抽出）は
1期生の `lorepochi_spec.md` と同一。

## セットアップ手順

1. **Supabase**: SQL Editor で `loreque_schema.sql` を全文実行（lq_ テーブル7つが作成される。既存テーブルには無影響）
2. **動作確認**: `index.html` をブラウザで開く → Googleログイン → メンバー0名の状態で起動
3. **公開（任意）**: GitHub に新リポジトリ（例: loreque）を作成して GitHub Pages で公開
   - push 前にセキュリティレビュー必須（グローバル CLAUDE.md ルール）

## セキュリティ

- `index.html` に埋め込まれている SUPABASE_ANON_KEY は **RLS 有効が大前提で公開許容**のキー。
  全 lq_ テーブルで RLS が有効＋authenticated のみ操作可になっていることを必ず確認すること。
  RLS が無効のテーブルが1つでもあると anon key で誰でも読み書きできてしまう。
- メンバーデータ入りのバックアップ JSON（`loreque_backup_*.json`）は個人情報を含むため
  `.gitignore` で除外済み。コミットしないこと。

## 既知の制約（1期生から踏襲）

- **month は年情報を持たない**（1〜12の整数）。年をまたいで運用すると、ストック累積計算の
  「初当選より前の週」判定（month×10+week の大小比較）が 12月→1月 で逆転する。
  年をまたぐ際はデータの持ち方の見直しを検討すること。
- メンバー0名の間は Supabase からのロードが「データなし」扱いになり、毎回「新規データで開始します」と表示される（最初のメンバー追加後は正常）。

## ロールバック手順

- **ローカル**: 「ロレクエ」フォルダをゴミ箱へ移動（`rm -rf` は使わない。Finder か `mv ~/.Trash/`）
- **Supabase**: `loreque_schema.sql` 末尾のコメントアウトされた DROP TABLE 7行を実行（lq_ のみ。1期生テーブルには触れない）
- ロレポチ側（フォルダ・テーブル）には何も書き込んでいないため、1期生への影響はゼロ

## GitHub情報
- GitHubユーザー名: ahaha48
- 1期生: ahaha48.github.io/lorepochi/（既存・触らない）
- 2期生デプロイ先（予定）: ahaha48.github.io/loreque/
