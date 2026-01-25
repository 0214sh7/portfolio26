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

## ブランチ命名規則

```
<type>/<what-to-do>
```

### type 一覧
- `feat` - 新機能
- `fix` - バグ修正
- `chore` - 雑務（設定変更、依存関係更新など）
- `docs` - ドキュメント
- `refactor` - リファクタリング
- `style` - スタイル変更
- `test` - テスト

例: `feat/add-dark-mode`, `fix/header-layout`, `chore/deploy-setting`

## コミットメッセージ規則

[Conventional Commits](https://www.conventionalcommits.org/) に従う。

```
<type>: <description>
```

- type はブランチ命名規則と同じ（`feat`, `fix`, `chore`, `docs`, `refactor`, `style`, `test`）
- 1行で簡潔に要約する
- 英語で記述する

例:
- `feat: add user authentication`
- `fix: resolve header layout issue`
- `chore: add GitHub Actions deploy workflow`

## デプロイ

GitHub Actions により、`main` ブランチへの push で自動デプロイされる。

### 仕組み
1. `main` に push
2. GitHub Actions が起動（`.github/workflows/deploy.yml`）
3. Astro をビルド（`dist/` 生成）
4. FTP でさくらのレンタルサーバーにアップロード

### 必要な GitHub Secrets
| Name | 説明 |
|------|------|
| `FTP_SERVER` | さくらのFTPサーバー名 |
| `FTP_USERNAME` | FTPユーザー名 |
| `FTP_PASSWORD` | FTPパスワード |
| `FTP_SERVER_DIR` | アップロード先ディレクトリ |

### 手動デプロイ
GitHub リポジトリの Actions タブから手動実行も可能。
