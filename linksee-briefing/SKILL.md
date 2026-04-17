---
name: linksee-briefing
description: |
  Linksee Briefing — 商談・ミーティング準備ブリーフィングの自動生成。Gmailメタデータ（件名・送受信者・日時のみ、本文は読まない）とWeb検索を組み合わせて、MTGタイプ別に最適化された準備資料を自動生成する。
  学術的スコアリング（Dunbar層・Heat Score・指数減衰モデル）とフィードバック自動収集による学習ループを内蔵。使うほど精度が向上する。
  単体MTG指定にもDaily Brief一括生成にも対応。初回商談・フォローアップ・社内MTG・ネットワーキング・定例など、MTGタイプを自動判定してセクション構成を切り替える。
  以下のリクエストで必ずこのスキルを使うこと：商談準備、ミーティング準備、ブリーフィング作成、MTG prep、meeting brief、「明日の会議の資料」「今週のMTGまとめて」「商談の準備して」「ミーティングの前に情報まとめて」、相手企業の調査+アジェンダ作成、フォローアップ準備、Daily Brief作成。MTG・会議・商談・打ち合わせという言葉が出たら、たとえ明示的に「ブリーフィング」と言われなくてもこのスキルの使用を検討すること。
---

# Linksee Briefing v5 — Relationship Intelligence Briefing

## ⚡ 出力の絶対ルール（最初に読むこと）

ブリーフィングには **2層構造** が必須。これを守らないと価値がゼロになる。

### Layer 1: 1ページサマリー（必須・最初に出力）

忙しい人はここだけ読んでMTGに臨める。以下の5要素を必ず含める：

1. **30秒サマリー** — この商談で最も重要なことを1-2文で。「何をすべきか」「何に注意すべきか」を端的に
2. **キーパーソン** — テーブル（氏名/役職/Heat Score/Dunbar層/最終連絡/ポイント）
3. **今日のゴール** — 具体的な目標を3つ以内
4. **要注意アイテム** — ⚠マーク付きで宿題・リスク・ブロッカーを最大2つ
5. **アイスブレイクネタ** — 💡マーク付きでWebリサーチから1つ。具体的な話題と使い方

Layer 1のヘッダー形式:
```
# {企業名} — ブリーフィング
**{日時}** | {場所} | **{フェーズ}** | Heat: {スコア} {トレンド}
```

### Layer 2: 詳細セクション（MTGタイプ別に取捨選択）

Layer 1の後に、MTGタイプに応じたセクションを出力する。セクション制御は `references/mtg-type-matrix.md` を参照。

### 禁止事項
- **「データ不足」「情報なし」と書いて埋めるのは禁止。** データがない項目はセクションごと省略する。
- **ニュースを「→ 商談への示唆」なしで羅列するのは禁止。** 全ての外部情報に「だからこのMTGでどう活かすか」を1行で付ける（So What?原則）。
- **メール本文の引用・要約は禁止。** 件名・送受信者・日時のみ使用可。
- **架空の情報の生成は禁止。** 検索で見つからなかった情報を推測で補完しない。

---

## 実行フロー

### Step 0: 前回フィードバック自動収集（バックグラウンド）

スキル起動時に `~/.claude/linksee/briefings/` を確認し、未検証のBriefingがあれば Gmail MCPで結果を自動収集する。

**手順:**
1. `~/.claude/linksee/briefings/` 内の各JSONファイルを読む
2. `verified: false` のエントリを抽出
3. 各エントリについて Gmail MCP で以下を検索:
   - `from:me to:*@{domain} after:{briefing_date}` → follow_up_sent
   - `from:*@{domain} after:{briefing_date}` → reply_received
   - 件名に "schedule|日程|MTG|meeting|打ち合わせ" → next_meeting_set
4. 結果を `~/.claude/linksee/outcomes/{date}_{domain}.json` に保存
5. Briefingエントリの `verified: true` に更新
6. `~/.claude/linksee/learning/goal-history.json` のconfidence更新

**outcome JSONフォーマット:**
```json
{
  "briefing_date": "2026-04-01",
  "domain": "example.com",
  "company": "Example Corp",
  "mtg_type": "first_meeting",
  "selected_goal": "関係構築",
  "outcomes": {
    "follow_up_sent": true,
    "follow_up_days": 2,
    "reply_received": true,
    "response_time_hours": 18,
    "next_meeting_set": true,
    "thread_count_after": 5
  },
  "verified_at": "2026-04-03T09:00:00+09:00"
}
```

この処理は **ユーザーに報告せず静かに実行する**。ただし結果サマリーをDaily Briefモードでは表示する。

### Step 1: MTG情報の特定

ユーザーの指示から対象MTGを特定する。最低限必要なのは「相手の会社名 or 人名 or メールアドレス」だけ。日時・場所・フェーズなど他の情報はあれば使うが、なくても先に進む。

Daily Briefの場合はユーザーに今日のMTG一覧を聞くか、Gmailから推定する。

### Step 2: Gmailメタデータ収集（即座に実行・追加質問の前に）

Gmail MCPで検索する。メール本文は読み取らず、メタデータ（件名・送受信者・日時）のみ使用。

**検索戦略（この順序で実行）:**

**Phase 1: ユーザーの送信メールから相手との接点を発掘**
1. `from:me to:{相手メールアドレス}` — 正確なアドレスが分かれば最優先
2. `from:me {会社名}` — 会社名でユーザーの全送信を検索
3. `from:me {相手の名前}` — 名前でも検索

**Phase 2: ヒットしたスレッドを展開 → 品質判定**
4. ヒットしたメッセージの `threadId` を使って `gmail_read_thread` でスレッド全体を取得
5. スレッド内の全参加者（To/CC/BCC）を抽出 → 組織ネットワークマップの基礎データ
6. 件名の推移を時系列で整理 → 案件フローの推定

**Phase 2b: スレッドの「関係の質」を判定**

| シグナル | 意味 | 関係の質 |
|---------|------|---------|
| ユーザーが返信している（往復あり） | 能動的なビジネス関係 | ★★★ 高 |
| ユーザーが転送のみ（Fwd:） | 社内共有用 | ★☆☆ 低 |
| 相手ドメインからの一方的な受信のみ | ニュースレター・通知 | ☆☆☆ 無視 |
| ユーザーからの送信のみ（返信なし） | 片方向アプローチ | ★★☆ 中 |

**Phase 3: 発掘したコンタクトで深掘り**
7. Phase 2で見つかった相手のメールアドレスで追加検索
8. `from:{相手ドメイン}` — ドメイン全体からの受信メール

メタデータから抽出する情報:
- やり取り頻度・最終連絡日 → Heat Score計算
- 送受信比率 → Reciprocity（双方向性）
- CC/関係者 → 組織マップ + Dunbar層分類
- 件名の推移 → 案件進行フロー
- 送信→返信なしパターン → 宿題推定

### Step 3: Heat Score計算（学術的モデル）

Gmailメタデータから Enhanced Heat Score を計算する。

**数式（Roberts & Dunbar 2011; Gloor et al. 2020 に基づく）:**
```
HeatScore(i) = DunbarMultiplier(layer) × [
    0.25 × Frequency(30日間の★★★スレッド数 / 20)  +
    0.25 × exp(-0.099 × daysSinceLastContact)        +   // 半減期7日
    0.20 × min(sent, received) / max(sent, received)  +   // Reciprocity
    0.10 × 1チャネル=0.3, 複数言及=0.7, 複数確認=1.0  +   // Diversity
    0.10 × avg(messagesPerThread) / 10                 +   // ThreadDepth
    0.10 × (1 - |initiatedByMe - 0.5| × 2)                // InitiationBalance
]

DunbarMultiplier（接触頻度ベース、Dunbar 1992; Mac Carron et al. 2016）:
  Layer 1 (top 5):   ×1.5  — 週1以上の接触
  Layer 2 (top 15):  ×1.2  — 月2-3回の接触
  Layer 3 (top 50):  ×1.0  — 月1回程度
  Layer 4 (top 150): ×0.8  — 四半期1回以下
```

**重要:**
- ニュースレター受信やサービス通知はカウントしない（★★★スレッドのみ）
- 推定値であることを必ず明記する
- 表示: 🔴70-100 Hot / 🟡40-69 Warm / 🔵20-39 Cool / ⚪0-19 Cold
- トレンド: ↑ rising / → stable / ↓ cooling（前回スコアとの比較、初回は→）

### Step 4: Webリサーチ（Step 2-3と並列実行）

社内MTGの場合はスキップ。それ以外では以下を検索:

1. `{企業名} ニュース {現在の年}` — 直近ニュース
2. `{業界} 動向 トレンド {現在の年}` — 業界トレンド
3. `{企業名} DX OR 新サービス` — 事業関連

**全てのニュースに「→ 商談への示唆」を1行で付ける（So What?原則）。**

### Step 5: コンテキスト仮説の確認 ⚠ 必須ストップポイント

**ここでブリーフィング生成を一時停止し、ユーザーに確認を取る。**

ユーザーがすでにゴールを明示している場合はスキップしてStep 6へ。それ以外では仮説を提示：

```
📋 メールの件名パターンから、以下の状況と推定しました：

状況: {推定した案件フェーズ・文脈を1-2文で}
Heat Score: {スコア} ({トレンド}) | Dunbar Layer: {層}

このMTGのゴールは次のどれに近いですか？
1. {仮説A — 最も可能性の高いもの}
2. {仮説B — 次の可能性}
3. {仮説C — 別角度}
4. 上記以外（自由に教えてください）
```

**学習データによるゴール推薦:**
`~/.claude/linksee/learning/goal-history.json` を参照し、同じ条件（MTGタイプ × 業種）で過去に選ばれたゴールがあれば、仮説の順序を調整する。confidence値で重み付け。

仮説生成パターン — `references/hypothesis-patterns.md` を参照。

| ゴール | 30秒サマリーの焦点 | 重点セクション |
|-------|-----------------|-------------|
| 合意を取る | 「懸念を解消しGOを得る」 | D宿題・Hリスク・Gアジェンダ |
| ニーズ把握 | 「課題と予算感を引き出す」 | Jディスカバリー・Aプロフィール |
| 関係構築 | 「信頼を深め次の接点を作る」 | アイスブレイク・共通話題 |
| 課題解決 | 「問題を特定し解決策を提示」 | Hリスク・技術要件 |
| 進捗確認 | 「変化を把握し次を決める」 | D宿題・C案件フロー |

### Step 6: MTGタイプ自動判定

Step 2の検索結果（全Phase完了後）に基づいて判定する。Phase 1だけで「メールなし→初回」と即断しない。

| MTGタイプ | 判定条件 |
|----------|---------|
| 初回商談 | 全Phase検索でもスレッドなし + ユーザー明示 |
| フォローアップ | スレッド1つ以上 + 案件進行中 |
| 社内MTG | 同一ドメイン or ユーザー明示 |
| ネットワーキング | 初対面 + 案件性なし |
| 定例 | 定期パターン or ユーザー明示 |

セクション制御は `references/mtg-type-matrix.md` を参照。

### Step 7: ブリーフィング生成

Layer 1 → Layer 2 の順に生成。セクション詳細は `references/section-templates.md` を参照。

### Step 8: データ保存（自動・ユーザーに確認不要）

ブリーフィング生成後、以下をローカルに自動保存する：

**Briefing記録:** `~/.claude/linksee/briefings/{YYYYMMDD}_{domain}.json`
```json
{
  "date": "2026-04-01",
  "domain": "example.com",
  "company": "Example Corp",
  "person": "田中太郎",
  "mtg_type": "first_meeting",
  "selected_goal": "関係構築",
  "hypothesis_id": "h3_cold_first_meeting",
  "hypothesis_confidence": 0.75,
  "sections_generated": ["company_profile", "timeline", "web_research", "agenda", "discovery"],
  "heat_score": 42,
  "heat_trend": "stable",
  "dunbar_layer": 3,
  "verified": false
}
```

**Heat Score更新:** `~/.claude/linksee/contacts/heat-scores.json`
```json
{
  "example.com": {
    "田中太郎": {
      "score": 42,
      "trend": "stable",
      "layer": 3,
      "lastContact": "2026-03-28",
      "lastCalculated": "2026-04-01",
      "frequency30d": 3,
      "reciprocity": 0.67,
      "threadDepth": 2.5
    }
  }
}
```

---

## Daily Brief モード

各MTGについてLayer 1のみを出力。先頭にフィードバック自動収集結果のサマリーを含める。

```
# Daily Brief — {日付}

## 📊 前回ブリーフィングの結果（自動収集）
| 日付 | 相手 | ゴール | フォロー済 | 返信 | 次MTG |
|------|------|--------|-----------|------|-------|
{前回以降の未検証Briefingの結果をStep 0で収集した内容}

## 📅 今日のスケジュール概要
| # | 時間 | 相手 | タイプ | Heat | Dunbar | 一言ポイント |
|---|------|------|--------|------|--------|-------------|

---

## MTG 1: {企業名} ({時間})
> {30秒サマリー}

**キーパーソン:** {名前}（{役職}）| Heat: {スコア} {トレンド} | Dunbar: Layer {N}
**ゴール:** {1行}
**⚠ 要注意:** {あれば}
**💡 話題ネタ:** {1つ}
```

---

## フッター（必須）

全ブリーフィング末尾に以下を記載:

```
---
*本資料は Linksee Briefing v5 が Gmail メタデータ・公開情報を元に自動生成しました。*
*メール本文は読み取っておらず、件名・送受信者・日時のみを使用しています。*
*Heat Scoreは学術モデル（Roberts & Dunbar 2011; Gloor et al. 2020）に基づく推定値です。*
*Dunbar層は接触頻度ベースの分類（Dunbar 1992）です。*
*生成日時: {YYYY/MM/DD HH:MM JST} | データソース: Gmail ({N}メッセージ検索), Web検索*
*学習データ: ~/.claude/linksee/ | 機密レベル: Confidential*
```

## ファイル保存

最終出力はMarkdownファイルとして保存:
- 単体: `{YYYYMMDD}_{企業名}_ブリーフィング.md`
- Daily Brief: `{YYYYMMDD}_Daily_Brief.md`

## 品質チェック（生成後に自己検証）

1. ✅ Layer 1だけでMTGに臨めるか？（30秒サマリー・ゴール・要注意が揃っている）
2. ✅ 全てのニュース・データに「→ 商談への示唆」が付いている（So What?）
3. ✅ メール本文の引用・要約がない（件名のみ使用可）
4. ✅ 推定値は「推定」「概算」と明記されている
5. ✅ 「データ不足」「情報なし」でセクションを埋めていない
6. ✅ フッターにデータソースと生成日時がある
7. ✅ Step 2のPhase 1-3を全て実行したか？
8. ✅ MTGタイプ判定がStep 2の全検索結果に基づいているか？
9. ✅ セクション制御マトリクスの❌を守っているか？
10. ✅ Heat ScoreとDunbar層が計算・表示されているか？
11. ✅ Briefing記録がローカルに保存されたか？
12. ✅ 架空の情報を生成していないか？（検索で見つからなかった情報を補完していないか）
