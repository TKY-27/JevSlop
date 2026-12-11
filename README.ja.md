# JevSlop

[English](README.md) | 日本語

JevSlop は、公開された `note.com` の記事を [TypeSafe Jev](https://typesafe.ai/) で全文評価し、記事全体の品質判定（`AI Slop` / `Not AI Slop`）、連続値の **AI Slop Score（0–100）**、および8項目の詳細指標を提示するWebアプリケーションです。評価対象は読み手から見た文章品質の特徴であり、**AI執筆の有無を判定する検出器ではありません**。

## 概要

公開記事の URL（`https://note.com/<ユーザー名>/n/<記事ID>`）を入力して **分析する** を実行すると、同一オリジンの Cloudflare Pages Function が記事を取得してタイトルと表示本文を抽出し、単一の `systemOne` リクエストで TypeSafe Jev（`jev-1.13.0`）へ評価を依頼します。

- **記事全体の直接判定**: 主判定ラベル（`AI Slop` / `Not AI Slop`）と `AI Slop Score` は、Jev が記事全体を読んで返す `choice` と5段階 `Score` から直接算出されます（8軸の平均や重み付き合算ではありません）。人間が書いた記事が高スコアになることも、丁寧に推敲されたAI補助記事が低スコアになることもあります。
- **8つの詳細評価軸**: 正の4軸（`informationDensity`・`specificity`・`personalEvidence`・`coherence`）と負の4軸（`redundancy`・`genericness`・`templatePhrasing`・`unnecessaryVerbosity`）をそれぞれ 0–100（`score * 25`）へ正規化し、確率分布・不確実性メタデータ・応答時間とともに表示します。
- **ブラインド全文評価**: Jev に渡す state は `{ title, body }` のみに限定し、URL・著者名・公開日・比較グループは送信しません。無断での本文切り詰めやチャンク分割も行いません。
- **タブ内比較履歴とエクスポート**: 同一タブ内で複数記事のスコアを比較し、数値結果とメタデータを CSV / JSON 形式で書き出せます（記事本文と API キーは出力対象外）。
- **日英UI・アクセシビリティ対応**: 初回アクセス時はブラウザ言語に応じて日本語 / 英語を選択し、設定から即時切り替え可能です。キーボード操作、`Escape` によるダイアログ終了、`prefers-reduced-motion`、モバイル表示に対応しています。

## APIキーの管理（BYOK）

画面右上の設定ボタンから、自身の TypeSafe API キーを入力して利用します。

- API キーはメモリと `sessionStorage` のみに保持され、`localStorage`・URL・エクスポート・ソースコードには一切保存されません。タブを閉じると破棄されます。
- 運営者共通キーは使用しません。Cloudflare Pages の環境変数に `TYPESAFE_API_KEY` を登録しないでください。

## データフローとプライバシー

```text
ブラウザ ── POST /api/evaluate (Authorization ヘッダ) ──▶ Cloudflare Pages Function
                                                               │
                                         ┌─────────────────────┴─────────────────────┐
                                         ▼                                           ▼
                            公開 note.com HTML を取得                 { title, body } + キーを送信
                                     note.com                               api.typesafe.ai
```

Pages Function（`functions/api/evaluate.ts`）は同一オリジンの `POST` のみを受け付け、全リダイレクトホップで `note.com` ホストを検証したうえで `{ title, body }` を抽出し、固定エンドポイント `https://api.typesafe.ai` へ `Authorization` ヘッダを転送します（SDK のログ出力と自動リトライは無効）。アプリケーション側でキーや記事本文を永続化・ログ記録することはありません。基盤レベルの処理は Cloudflare および TypeSafe の各ポリシーに準拠します（詳細は [SECURITY.md](SECURITY.md) を参照）。

## 開発と検証

**Node.js 22.12 以降**が必要です。

```sh
npm install
npm run dev
```

`npm run dev` を実行すると静的エクスポートがビルドされ、Pages Functions 互換のローカルサーバーが `http://localhost:8788` で起動します（`.env` は不要）。

| コマンド | 内容 |
| --- | --- |
| `npm test` | 単体テスト・境界テストの実行 |
| `npm run lint` | ESLint による静的解析 |
| `npm run typecheck` | TypeScript の型検査 |
| `npm run build` | `out/` への静的エクスポート生成 |

固定された評価ルーブリックと仕様契約は [SPEC.md](SPEC.md)、ブラインド評価プロトコルは [EXPERIMENT.md](EXPERIMENT.md) を参照してください。

## Cloudflare Pages へのデプロイ

[`TKY-27/JevSlop`](https://github.com/TKY-27/JevSlop) を Cloudflare Pages に接続し、以下を設定します。

| 設定項目 | 値 |
| --- | --- |
| Framework preset | Next.js (Static HTML Export) |
| Production branch | `main` |
| Build command | `npx next build` |
| Build output directory | `out` |
| Root directory | `/` |
| Environment variables | 設定不要 |

静的 UI は `out/` から配信され、`functions/api/evaluate.ts` が `/api/evaluate` として自動的にマウントされます。一般公開時は必要に応じて Cloudflare 側で `/api/evaluate` にレート制限を設定してください（Function 内の `Origin` / `Sec-Fetch-Site` 検証はリクエスト元保護であり、認証やレート制限の代替ではありません）。

## 制約事項

無料で全文公開されている 100 Unicode 文字以上（HTML 最大 3 MiB）の `note.com` 記事のみに対応します。有料・非公開・削除済み・非 HTML・サイズ超過・未対応レイアウトのページは安全側で拒否（fail closed）します。画像・音声・動画・埋め込みコンテンツは評価対象外です。TypeSafe 側のトークン上限（リクエスト全体 `64k` / state + 最長質問 `32k`）、通信状態、言語間のキャリブレーション差が結果に影響する場合があり、Confidence は真値の保証ではありません。

## ライセンス

[MIT](LICENSE)
