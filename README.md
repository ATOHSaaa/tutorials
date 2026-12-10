# ゼロから学ぶ Web チュートリアル

ブラウザ上で読める日本語の Web 開発チュートリアル集です。基礎からフレームワーク・実践スキルまで、レッスン・クイズ・デバッグ問題で学べます。

## 公開 URL・デモ

| URL | 確認結果（2026-12-10） |
|-----|------------------------|
| [https://atohsaaa.github.io/tutorials/](https://atohsaaa.github.io/tutorials/) | **HTTP 200** — タイトル「ゼロから学ぶWebチュートリアル」の HTML を返却。GitHub Pages API の `html_url` と一致 |
| `https://tutorials.atohs.me` | 応答なし（カスタムドメイン未設定） |
| このリポジトリ専用の `workers.dev` URL | リポジトリ内に公開用の記載なし |

**デプロイ**: `main` への push で GitHub Actions（`.github/workflows/deploy.yml`）が `npm run build:pages` を実行し、GitHub Pages（`build_type: workflow`、ソース `main` / `/`）へ公開。

> **注意**: 取得した `Last-Modified` は 2026-09-29 で、リポジトリの `main` の更新より古い場合があります。マージ後に workflow が成功すると公開物が更新されます。

## 主な機能

- **コース一覧（ハブ）**: 全 **51 コース・521 レッスン**（`src/data/tutorials.ts`）を「基礎」「フレームワーク & React 応用」「実践スキル」に分類
- **レッスン**: 見出し・説明・コード例・ヒント付き。「完了にする」で進捗を記録
- **進捗管理**: コースごとの完了をブラウザの `localStorage` に保存
- **マイページ（`/mypage`）**: XP・レベル、コース別進捗
- **理解度チェック（`/quizzes`）**: コース別の四択クイズ
- **デバッグ問題集（`/debug`）**: バグ原因の選択と解説

### コース例（抜粋）

| 区分 | 例 |
|------|-----|
| 基礎 | HTML, CSS, Tailwind CSS, JavaScript, TypeScript, Git, npm, HTTP, DB 入門（14 レッスン）, SQL, Node.js |
| フレームワーク & React 応用 | React, Next.js, Vue.js, Astro, Vite, shadcn/ui, Prisma, GraphQL, Supabase など |
| 実践スキル | アクセシビリティ, DevTools, SEO, Web セキュリティ, Docker, CI/CD, Cloudflare 入門, Hono 投稿サイト, Hono 小説投稿サイト など |

一覧の正は `src/data/tutorials.ts` です。

## 使い方

1. [公開 URL](https://atohsaaa.github.io/tutorials/) を開く（またはローカルで `npm run dev`）
2. コースを選び、レッスンを順に読む
3. 理解できたら「完了にする」で進捗を記録
4. ヘッダーの **クイズ** / **デバッグ** から復習
5. レベル表示から **マイページ** で全体の進捗を確認

アカウント登録はなく、進捗は利用中のブラウザにのみ保存されます。

## ローカルでの動かし方

### 前提

- [Node.js](https://nodejs.org/) — CI では **22**（`.github/workflows/deploy.yml`）
- npm

### セットアップと起動

```bash
git clone https://github.com/ATOHSaaa/tutorials.git
cd tutorials
npm ci
npm run dev
```

表示された URL（多くは `http://localhost:5173`）を開きます。

### その他のコマンド

| コマンド | 内容 |
|----------|------|
| `npm run build` | `tsc -b` のあと `dist/` に本番ビルド |
| `npm run build:pages` | GitHub Pages 用（`base`: `/tutorials/`）ビルド + `scripts/prerender-pages.mjs` |
| `npm run preview` | ビルド成果物のローカルプレビュー |
| `npm run lint` | Oxlint |

ローカルは `base` が `/` です。Pages と同条件で試す場合は `GITHUB_PAGES=true npm run build` のあと `npm run preview` を使います。

## 使っている技術

- [React](https://react.dev/) 19、[TypeScript](https://www.typescriptlang.org/)
- [React Router](https://reactrouter.com/)
- [Vite](https://vite.dev/) 8
- [Oxlint](https://oxc.rs/)
- GitHub Pages + GitHub Actions

## 作者

伊藤祥太（あとーす）

- Web: [https://atohs.me](https://atohs.me)（作者サイト。チュートリアル本体は上記 GitHub Pages）
- X: [@atohsaaa](https://x.com/atohsaaa)