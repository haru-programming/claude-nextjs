# Next.js × TypeScript ハンズオン学習プラン (Plan.md)

このファイルは、Next.js/TypeScriptを実務レベルまで習得するための、コーポレートサイト制作を通じたカリキュラムトラッカーです。各Phase完了時にチェックボックスを更新し、変更が入ったら本ファイルを更新します。

---

## 1. 成果物の仕様 (確定)

| 項目 | 決定 |
|---|---|
| サイトジャンル | **事業会社コーポレートサイト** |
| 想定業種 | **架空のBtoB SaaSスタートアップ**: `Stackline` / 中小企業向けバックオフィス業務効率化SaaS (仮) |
| デザインテーマ | **Corporate Trust** — プライマリ **teal `#0F766E`** (仮、Phase 3で微調整) |
| Headless CMS | **microCMS** (無料枠) |
| お問い合わせ | **Resendでメール送信のみ** (DB保存なし) |
| デプロイ | **Vercel** Hobby (無料) |
| リポジトリ | GitHub |
| ペース | 週5-8時間 / 2-3ヶ月で完走 (トータル約50-70h) |

### ページ構成 (App Router)

- `/` トップ (ヒーロー、事業ハイライト、実績抜粋、ニュース抜粋、CTA)
- `/services` 事業/サービス一覧 → `/services/[slug]` 詳細
- `/works` 実績一覧・フィルタ → `/works/[slug]` 詳細
- `/news` お知らせ一覧・タグ → `/news/[slug]` 詳細
- `/about` 会社概要 (沿革、代表メッセージ、メンバー、アクセス)
- `/contact` お問い合わせフォーム → `/contact/thanks`
- `/privacy`, `/terms`

### 全ページ共通で盛り込む要素

- microCMSから型安全なフェッチ (Zodで返却値検証)
- 動的Metadata / OG画像 / JSON-LD (`Organization`, `Article`, `BreadcrumbList`)
- sitemap.xml / robots.txt
- Draft Mode (編集者プレビュー)
- next/image + next/font 最適化
- レスポンシブ (375 / 768 / 1440px)
- ダーク/ライト両対応
- WCAG AA アクセシビリティ

---

## 2. 技術スタック

- **フレームワーク**: Next.js 15+ (App Router) / React 19+
- **言語**: TypeScript (strict + noUncheckedIndexedAccess)
- **UI**: Tailwind CSS v4 / shadcn/ui / Radix Primitives
- **CMS**: microCMS (`microcms-js-sdk`) + Zod
- **フォーム**: React Server Actions + Zod + react-hook-form
- **メール**: Resend + React Email
- **フォント**: Inter, Noto Sans JP (next/font セルフホスト)
- **アイコン**: lucide-react
- **リンター/フォーマッタ**: ESLint (Next.js公式) + Prettier
- **パッケージマネージャ**: pnpm
- **デプロイ**: Vercel
- **モニタリング**: Vercel Analytics (Web Vitals)

---

## 3. Phaseチェックリスト

### Phase 0: 環境構築とツールチェーン
- [ ] Node.js LTS (v22+) / pnpm がインストール済み
- [ ] VS Code 拡張導入 (ESLint / Prettier / Tailwind IntelliSense / TypeScript Next.js Plugin)
- [ ] GitHub リポジトリ作成 + ローカルclone
- [ ] `create-next-app` で App Router + TS + Tailwind + ESLint + `src/` + `@/*` alias
- [ ] `next.config.ts` に切り替え、`typedRoutes: true` を有効化
- [ ] `tsconfig.json` に `strict: true` + `noUncheckedIndexedAccess: true`
- [ ] `pnpm dev` でローカル起動確認
- [ ] Vercelにリポジトリ連携、プレビューデプロイ成功
- [ ] 架空社名・事業内容を仮決め (README.mdに記載)

### Phase 1: TypeScript基礎
- [ ] プリミティブ / 配列 / タプル / オブジェクト型を書けた
- [ ] `interface` vs `type` の使い分けを理解した
- [ ] Union / Intersection / Discriminated Union を書けた
- [ ] `unknown` と `never` の使い分けを理解した
- [ ] ユーティリティ型 (`Partial` `Pick` `Omit` `Record` `ReturnType`) を実際に使った
- [ ] Generics を1つ書けた
- [ ] `src/types/` にドメイン型を1つ定義した

### Phase 2: App Router の基礎
- [ ] Route Groups `(site)` `(legal)` を作った
- [ ] `layout.tsx` / `page.tsx` / `loading.tsx` / `error.tsx` / `not-found.tsx` を作った
- [ ] Dynamic Route `[slug]` を作った
- [ ] `<Link>` / `useRouter` / `redirect()` / `notFound()` を使った
- [ ] 静的Metadata + `generateMetadata` を書いた
- [ ] `sitemap.ts` / `robots.ts` を実装した

### Phase 3: Tailwind CSS + レスポンシブ設計
- [ ] Mobile-first で全ページのモバイル/タブレット/デスクトップ完成
- [ ] Dark mode 切替が動作
- [ ] shadcn/ui を導入、Button / Card / Input を配置
- [ ] Container / Grid / Flex パターンで一貫したレイアウト
- [ ] `clamp()` + `next/font` で流体タイポグラフィ

### Phase 4: Server Components とデータフェッチ
- [ ] Server / Client Components の境界を理解し `'use client'` を最小限に
- [ ] `fetch` のキャッシュ挙動を把握 (`revalidate`, `cache`)
- [ ] Request Memoization、並行フェッチのパターンを書いた
- [ ] `Suspense` + `loading.tsx` でスケルトン表示

### Phase 5: Headless CMS 連携
- [ ] microCMS のサービス作成、コンテンツモデル定義 (news / works / services / members)
- [ ] `microcms-js-sdk` + Zod で型安全クライアント
- [ ] 一覧/詳細でリッチテキスト → Sanitize済みHTML表示
- [ ] `next/image` の `remotePatterns` にmicroCMSドメイン追加
- [ ] タグ/カテゴリでの絞り込み + ページネーション

### Phase 6: フォームと Server Actions (お問い合わせ)
- [ ] `<form action={serverAction}>` + `useActionState` で送信
- [ ] Zod バリデーション (メール形式、必須、文字数)
- [ ] Honeypot によるスパム対策
- [ ] Resend で自分宛にメール通知
- [ ] React Email でメールテンプレ (プレーン & HTML)
- [ ] 送信後 `/contact/thanks` にリダイレクト
- [ ] エラー時のUI (フィールドエラー / 全体エラー)

### Phase 7: Draft Mode と再検証
- [ ] Draft Mode の有効/無効 API 実装
- [ ] microCMSプレビューURL (シークレット付き) 連携
- [ ] `revalidateTag` を Route Handler で受けてCMS Webhookから呼ぶ
- [ ] タグベースキャッシュ設計

### Phase 8: 検索 / フィルタ / URL State
- [ ] `useSearchParams` でクエリを扱う
- [ ] news / works でカテゴリ絞り込みとページ送りが動く
- [ ] `useTransition` でシームレスな更新体験

### Phase 9: SEO / メタデータ / パフォーマンス
- [ ] 全ページの動的Metadata + OG画像 (`opengraph-image.tsx`)
- [ ] JSON-LD (Organization / Article / BreadcrumbList) 埋め込み
- [ ] `next/font` セルフホスト + プリロード
- [ ] Bundle Analyzer で不要ライブラリ削減
- [ ] Lighthouse Performance / A11y / SEO / Best Practices 全て90+

### Phase 10: エラーハンドリング / モニタリング
- [ ] 各ルートで `error.tsx` 実装 (retry可能)
- [ ] `global-error.tsx` 実装
- [ ] Vercel Analytics 導入、Web Vitals 監視

### Phase 11: デプロイと運用
- [ ] Vercel 本番デプロイ、環境変数設定
- [ ] Preview Deployments で PRごとの確認フロー
- [ ] `.vercel.app` サブドメインで公開
- [ ] Search Console 登録
- [ ] OGP検証 (Twitter / Facebook)
- [ ] README にサイトURL + スクリーンショット

### Phase 12 (発展・任意):
- [ ] E2E テスト (Playwright: お問い合わせフォーム)
- [ ] Sentry 導入
- [ ] i18n (ja/en)
- [ ] View Transitions API
- [ ] Storybook

---

## 4. デザインシステム (Corporate Trust)

### カラー (CSS Variables で定義)

```css
/* Light */
--background: #FFFFFF;
--foreground: #0F172A; /* slate-900 */
--muted: #F1F5F9;      /* slate-100 */
--muted-foreground: #64748B; /* slate-500 */
--primary: #0F766E;    /* teal-700  ← Phase 0で navy #1E3A8A と2択 */
--primary-foreground: #FFFFFF;
--border: #E2E8F0;     /* slate-200 */
--ring: var(--primary);

/* Dark */
--background: #0F172A;
--foreground: #F8FAFC;
--muted: #1E293B;
--muted-foreground: #94A3B8;
--primary: #14B8A6;
--primary-foreground: #0F172A;
--border: #334155;
```

### タイポグラフィ

- 見出し英: Inter (SemiBold, Bold)
- 本文英: Inter (Regular)
- 日本語: Noto Sans JP (Regular / Medium / Bold)
- 数字: `font-variant-numeric: tabular-nums`

### ブレークポイント

- モバイル: 375px 基準 (default)
- タブレット: `md:` 768px
- デスクトップ: `lg:` 1024px / `xl:` 1440px

### 余白スケール

Tailwindのデフォルト (4px刻み) を使用。セクション間の縦余白は `py-16 md:py-24 lg:py-32` を基本形とする。

---

## 5. 進め方のルール

- 各Phase冒頭で「今回のゴール」「読む公式ドキュメント」「実装タスクリスト」を提示
- 学習者がコードを書く → Claudeが差分レビュー → 改善提案 → 再実装のループ
- Phase完了時はチェックボックスを更新して `git commit`
- 途中で仕様変更があれば本ファイルを更新してからコミット
- 詰まったら「わからない」で止めてOK、こちらから公式ドキュメントの該当章を貼る

---

## 6. 参考リンク

- [Next.js公式 App Router](https://nextjs.org/docs/app)
- [Next.js公式 Learn: Dashboard App](https://nextjs.org/learn/dashboard-app) — 一部の考え方を援用
- [TypeScript公式 Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [Next.jsの考え方 (Zenn / akfm)](https://zenn.dev/akfm/books/nextjs-basic-principle)
- [App Routerベストプラクティス (Qiita / YushiYamamoto)](https://qiita.com/YushiYamamoto/items/9480b7c5fa5430003cee)
- [microCMS 公式ドキュメント](https://document.microcms.io/)
- [Resend 公式](https://resend.com/docs)
- [shadcn/ui](https://ui.shadcn.com/)
- [Tailwind CSS](https://tailwindcss.com/docs)

---

## 7. 現在のPhase

**Phase 0: 環境構築とツールチェーン** 進行中

次のアクション: Node.js / pnpm の確認と、`create-next-app` 実行。
