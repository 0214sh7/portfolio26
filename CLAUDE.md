# Portfolio Site

静的ポートフォリオサイト

## 技術スタック

- **フレームワーク**: Astro
- **スタイリング**: Tailwind CSS v4
- **言語**: TypeScript (strict mode)

## プロジェクト構造

```
src/
├── components/    # 再利用可能なコンポーネント
├── layouts/       # ページレイアウト
├── pages/         # ルーティング（ファイルベース）
└── styles/        # グローバルCSS
public/            # 静的アセット
```

## コマンド

```bash
npm run dev      # 開発サーバー起動 (localhost:4321)
npm run build    # 本番ビルド (dist/ に出力)
npm run preview  # ビルド結果のプレビュー
```

## コンポーネント一覧

- `Header` - ナビゲーションヘッダー
- `Hero` - ファーストビュー
- `About` - 自己紹介
- `Skills` - スキル一覧（プログレスバー付き）
- `Projects` - プロジェクトカード
- `Experience` - 経歴タイムライン
- `Certifications` - 資格一覧
- `Blog` - ブログ記事一覧
- `Contact` - 連絡先・SNSリンク
- `Footer` - フッター

## カスタマイズ

`src/pages/index.astro` 内のデータを編集してください:
- `profile`: 名前、キャッチコピー
- `skills`: スキルと習熟度
- `projects`: プロジェクト情報
- `experiences`: 職歴・学歴
- `certifications`: 資格
- `contact`: メール、SNSリンク

## デプロイ

Vercel、Netlify、GitHub Pages などに対応。
`dist/` フォルダの内容をデプロイしてください。
