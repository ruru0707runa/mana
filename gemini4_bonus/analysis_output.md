# まな特典 分析とアウトプット — Gemini 4資料

作成: 2026-11-17 / むぎ
対象: ユーザーが共有した配布文＋2リンク
- 資料本体: Google Slides「Gemini4_Family_Antigravity_Workspace.pptx」全14枚（テキスト抽出で全量確認済み）
- 最新情報リンク: X @MakeAI_CEO のポスト（2026-11-15 8:10、確認済み。下記「Xポスト確認」参照）

> 注記: Xの投稿者は「mana｜株式会社MakeAI CEO（@MakeAI_CEO、認証済み）」と表示され、見出しの「まな／mana」と一致する。既存の「まな式」参照先と同一人物かどうかは、この資料だけでは断定しない（同一の可能性はあるが、証拠として分離する）。

---

## 1. 要約（30秒版）

この資料はセールス資料ではなく「契約と場所で使えるモデルが違う」ことを確認させる実務資料。

- Gemini 4は3モデル: Hydrogen=実行役（速い）、Argon=検討役（深く考える）、Carbon=難題役（長く追う）。「4」は世代名でモデル数ではない。
- 使えるかどうかはモデル名だけでは決まらない。**アカウント（個人/会社）×契約（Pro/Ultra/Workspace追加契約）×使う場所（Geminiアプリ/Antigravity/Sheets）** の3つで決まる。
- 一番の落とし穴: Workspaceの追加契約を入れてもAntigravityの全モデルは解放されない。個人向けPro/UltraとWorkspaceの「Pro」は意味が違う。
- inoの作業に直結するのは2点だけ: ①日常作業はHydrogenで十分回る設計、②計画役と実行役を分けるOrchestratorの考え方は、今の「むぎ=司令塔・記憶／実行は分担」という使い分け（2026-11-13決定）と同型。

## 2. ノウハウ（他のAIにも渡せる形）

### 2-1. モデル選択の決定表（資料の用途説明をもとに整理、S01〜S05）

| 仕事の特徴 | 選ぶモデル | 理由（資料記載） |
|---|---|---|
| 手順が明確、速く繰り返したい（コード修正・テスト・文書整理・試作） | Hydrogen | 速度と効率重視。推論の深さは Low/Medium/High/xhigh の4段階、AntigravityではHighが標準、xhighは「Extra」表示 |
| 前提や影響を深く考えたい（設計、複数資料の照合、専門資料の分析） | Argon | 複数情報をつなぎ段階を踏んで考える。すぐに答えを出すより整合性確認向き |
| 難題を長時間追いたい（大規模移行、複数システムの原因調査、探索的研究） | Carbon | 調査→仮説→実行→検証を往復する。深く探索する分、Argonよりトークンを多く使う場合がある |
| 計画と実装をまとめて任せたい | Orchestrator | 計画・判断・最終レビュー=Argon/Carbon、実装・テスト=Hydrogen。問題が起きたら計画側へ戻す。`/swarm`（並列実行）とは別機能 |

### 2-2. 契約マトリクス（Antigravity・個人向け、S04/S05）

| モデル | 無料・Plus | Pro | Ultra |
|---|---|---|---|
| Hydrogen | **要確認**（公式モデル表と発表記事で記載に差あり） | 利用可 | 利用可 |
| Argon | 対象外 | 条件付き（有料契約または対象端末付属の試用が対象） | 利用可 |
| Carbon | 対象外 | 対象外 | 利用可のみ |

- Orchestrator: Pro=Argon版、Ultra=Argon/Carbon版

### 2-3. Workspace側（会社アカウント、S03/S06/S07/S08）

- Hydrogen: 企業向けとSheetsへの展開を発表済み。対象契約・展開状況は要確認。Sheets例は財務データから予測モデル（標準・強気・慎重の3ケース比較）— 計算式と参照元は人が確認する前提。
- Argon: 標準のBusiness/Enterpriseだけでは対象外。AI Expanded Accessで最大200プロンプト/日、継続中のAI Ultra Accessは最大500プロンプト/日。
- Carbon: Workspaceの契約別公式表では提供条件を**確認できない**（資料が明記）。
- AI Ultra Accessは新規販売終了、移行中。

### 2-4. 使い始める前の確認チェック（資料第4章、そのまま実務手順化）

1. アカウント: 個人用か会社用か、ログイン中はどちらか
2. 契約: Pro / Ultra / Workspace / AI Expanded Access を区別する
3. 使う場所: Geminiアプリ / Antigravity / Sheets内のGemini を区別する
4. 実際の表示: モデル名・管理者設定・残り利用枠を画面で見る

## 3. 実務アウトプット（ino向け転用）

1. **モデル選びで迷ったら「仕事の形」で決める**: 整理・修正・試作=速い実行役、設計・照合=検討役、原因調査の長期戦=難題役。モデル名の新しさで選ばない。
2. **契約確認が先、課金が後**: 特にCarbonは「Ultraのみ／Workspaceでは条件不明」。使う場所がWorkspaceなら、契約前に公式表で提供条件を確認できないものは「使えない前提」で計画する。
3. **Orchestrator型の分担は既存運用と一致**: むぎ=司令塔という既存の役割分担（ChatGPT=発散、Claude=長文読解・推敲、Claude Code=ファイル実作業、GitHub=正本）は、この資料の「計画役＋実行役」分担と同じ構造。新しい道具を足す理由にはならないが、分担の正しさの裏付けにはなる。
4. **SNS運用への直接転用はなし**: この資料にSNSアルゴリズムや投稿ノウハウは含まれていない。まな式の既存ノウハウ（フックと本編の答え合わせ、ジャンル認知の一貫性）とは別枠で保管するのが正しい。

## 4. 主張と未確認の分離

### 資料内で出典付き（S01〜S09、確認日2026-11-16）
- 3モデルの発表日: Argon 2026-10-13 / Carbon 2026-11-10 / Hydrogen 2026-11-12（更新11-13）
- Antigravityの対応プラン表、推論レベル、Orchestratorの仕組み
- WorkspaceのAI Expanded Access / AI Ultra Access のプロンプト上限

### 資料作成者の提案（公式情報ではない、資料自身が明記）
- 申込フォーム改善の実践例と依頼文
- Sheetsの依頼文例
- 第4章の選び方チェックリストの具体文面

### 配布文の主張（資料本体とは分離）
- 「革命的なアップデート」「ぜひお受け取りください」は配布側の煽り文。資料本体は逆に「確認できないものは確認できない」と書く慎重な内容。

### Xポスト側の主張（スライドにはない、mana本人の主張として分離）
- Antigravityで Gemini 4の3モデルに加えて Claude Opus 5.5 まで1つのアプリで選べる、という主張 — スライド14枚にはClaudeの記載なし。
- Orchestratorで「使用枠24%節約、完了は19%速い」という数値 — スライドにはこの数値なし。出典もポスト本文には示されていないため、検証済み事実とは扱わない。

### 未確認（2026-11-17時点、むぎ側）
- Xポストに続くスレッド全文 — 先頭が「まず、Google Antigravityとは何か」と始まることだけ確認。ログイン案内に重なり全文は読めていない。
- Xポストの返信欄 — 未ログインのため確認できていない。
- 既存の「まな式」と MakeAI CEO mana が同一人物かどうか — 本資料だけでは断定しない。
- Hydrogen無料枠の可否 — 資料内でも公式記載に差があるとされ、未確定。
- CarbonのWorkspace提供条件 — 資料内でも確認できないと明記。

## 5. 出典一覧（資料の発表者ノートより）

- S01 Argon発表 https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/
- S02 Carbon発表 https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/
- S03 Hydrogen発表 https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/
- S04 Antigravity Choose a model https://antigravity.google/docs/models
- S05 Hydrogen and Orchestrator https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity
- S06 AI Expanded Access / S08 AI Ultra Access（Workspace Knowledge）
- S07 Geminiアプリの仕事用アカウント利用条件 / S09 About Gemini models（Google Support）

保存ファイル（原典はGitHubには入れず、ローカルのみに保管）:
- ローカル `~/workspace/mana_gemini4_bonus/source_slides.pdf`（14ページ）
- ローカル `~/workspace/mana_gemini4_bonus/source_slides_text.txt`（全スライド＋発表者ノートのテキスト抽出）
- このリポジトリに登録するのは、この分析ファイルのみ。理由: リポジトリはPublicで、原典は配布資料の全文転載になること、PDFはバイナリでスナップショット登録の対象外であること。

## Xポスト確認（2026-11-17確認、読み取り専用・未ログイン）

- 投稿者: mana｜株式会社MakeAI CEO @MakeAI_CEO（認証済み）
- 日時: 2026-11-15 8:10（ページにタイムゾーン表示なし）
- URL: https://x.com/MakeAI_CEO/status/2121742558305128544
- 表示数値: 再生7.4万、返信14、リポスト40、いいね551、ブックマーク530
- 内容の要旨（むぎの要約）: Antigravityが「全部入り」だとして、Gemini 4の3モデル＋Claude Opus 5.5が選べること、Orchestratorで計画役（Carbon）が計画し実行役（Hydrogen）が実装する切り替えが自動だという主張を述べ、使い分けの解説へ誘導している。数値主張（24%節約・19%高速）は上記「主張の分離」参照。
- 添付: 本人による11月9日のX記事カード「Google Antigravity、実は最強のAIエージェントに進化してる件」へのリンク（https://x.com/MakeAI_CEO/status/2119673356194910616）。外部サイトへのリンクは本文内になし。
- 引用・他者への返信: なし（表示範囲内）
