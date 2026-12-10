# ゼロから学ぶ Web チュートリアル

Web 開発の基礎からフレームワーク・実践スキルまで、ブラウザ上で読めるレッスンとクイズをまとめたチュートリアルサイトのソースコードです。

## 公開 URL

- **GitHub Pages**: [https://atohsaaa.github.io/tutorials/](https://atohsaaa.github.io/tutorials/)  
  （`vite.config.ts` の設定および `.github/workflows/deploy.yml` による `main` ブランチへのデプロイ）

## 主な機能

- **コース一覧（ハブ）**: 全 51 コース・521 レッスンを「基礎」「フレームワーク & React 応用」「実践スキル」の 3 区分で一覧表示
- **レッスン**: 各コースは複数レッスンで構成。見出し・説明・コード例・ヒント付きで学習し、「完了にする」で進捗を記録
- **進捗管理**: コースごとの完了状態をブラウザの `localStorage` に保存（コース一覧やサイドバーで進捗率を表示）
- **マイページ（`/mypage`）**: レッスン完了に応じた XP・レベル、コース別の進捗サマリ
- **理解度チェック（`/quizzes`）**: 各コース用の四択クイズを一覧から挑戦（ベストスコアなども `localStorage` に保存）
- **デバッグ問題集（`/debug`）**: バグのあるコードから原因を選び、解説と修正例を確認する実践問題

### コース例（抜粋）

| 区分 | 例 |
|------|-----|
| 基礎 | HTML, CSS, Tailwind CSS, JavaScript, TypeScript, Git, npm, HTTP, DB 入門, SQL, Node.js |
| フレームワーク & React 応用 | React, Next.js, Vue.js, Astro, Vite, shadcn/ui, Prisma, GraphQL, Supabase など |
| 実践スキル | アクセシビリティ, DevTools, SEO, Web セキュリティ, Docker, CI/CD, Cloudflare 入門, Hono 投稿サイト など |

コースの追加・レッスン数は `src/data/tutorials.ts` を参照してください。

## 使い方

1. 上記の公開 URL を開く（またはローカルで開発サーバーを起動する）
2. トップページから学びたいコースを選ぶ
3. レッスンを順に読み、理解できたら「完了にする」を押して進捗を記録する
4. ヘッダーの **クイズ** で理解度チェック、**デバッグ** でデバッグ問題に挑戦できる
5. レベル表示から **マイページ** で全体の学習状況を確認できる

アカウント登録はなく、進捗は利用中のブラウザにのみ保存されます。

## ローカルでの動かし方

### 前提

- [Node.js](https://nodejs.org/)（CI では Node.js 22 を使用 — `.github/workflows/deploy.yml`）
- npm

### セットアップと起動

```bash
git clone https://github.com/ATOHSaaa/tutorials.git
cd tutorials
npm ci
npm run dev
```

Vite の開発サーバーが起動します。表示される URL（通常は `http://localhost:5173`）をブラウザで開いてください。

### その他のコマンド

| コマンド | 内容 |
|----------|------|
| `npm run build` | TypeScript のビルドチェックのあと、本番向け静的ファイルを `dist/` に出力 |
| `npm run build:pages` | GitHub Pages 用（`base` を `/tutorials/` に設定）のビルドとルートのプリレンダー（`scripts/prerender-pages.mjs`） |
| `npm run preview` | `npm run build` 後の出力をローカルでプレビュー |
| `npm run lint` | [Oxlint](https://oxc.rs/docs/guide/usage/linter) によるリント |

ローカル開発時のパスは `/` です。GitHub Pages 相当で確認する場合は `GITHUB_PAGES=true npm run build` のあと `npm run preview` を利用してください。

## 使っている技術

- **フロントエンド**: [React](https://react.dev/) 19、[TypeScript](https://www.typescriptlang.org/)
- **ルーティング**: [React Router](https://reactrouter.com/)
- **ビルド**: [Vite](https://vite.dev/) 8
- **リント**: [Oxlint](https://oxc.rs/)
- **ホスティング**: GitHub Pages（GitHub Actions で `main` への push 時に `npm run build:pages` を実行）

## 作者

伊藤祥太（あとーす）

- Web: [https://atohs.me](https://atohs.me)
- X: [@atohsaaa](https://x.com/atohsaaa)