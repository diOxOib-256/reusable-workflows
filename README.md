# reusable-workflows

複数のリポジトリから共通利用できる GitHub Actions の Reusable Workflows 集です。

---

## Cloudflare Pages デプロイ（`deploy-cloudflare-pages.yml`）

Vite / React / Next.js（Static Export） / Astro / 静的 HTML などのプロジェクトを自動判別し、**型チェック・テスト・Lint・ビルド・Cloudflare Pages へのデプロイ**を一括で行います。

- `pull_request` 時：検証＆ビルドのみ自動実行（デプロイはスキップ）
- `push` / `workflow_dispatch` 時：検証＆ビルド完了後に Cloudflare Pages へデプロイ
- `npm` / `pnpm` / `yarn` / ビルドなし静的サイトを自動判別
- `package.json` に存在するスクリプト（`typecheck` / `test` / `lint` / `build`）のみ自動実行

### 最小構成での呼び出し方

各アプリ側の `.github/workflows/deploy-cloudflare.yml` に以下を配置するだけです：

```yaml
name: Build & Deploy to Cloudflare Pages

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  deployments: write

jobs:
  cloudflare:
    uses: diOxOib-256/reusable-workflows/.github/workflows/deploy-cloudflare-pages.yml@main
    with:
      project_name: ${{ vars.CLOUDFLARE_PAGES_PROJECT }}
    secrets: inherit
```

> `project_name` を省略（または `CLOUDFLARE_PAGES_PROJECT` 未設定）の場合、**呼び出し元のリポジトリ名（小文字変換）** が自動的に Cloudflare Pages のプロジェクト名として使われます。

### 各リポジトリ側で必要な Secrets

**Settings → Secrets and variables → Actions** に以下を登録します：

| 種別 | 名前 | 内容 |
| :--- | :--- | :--- |
| Secret（必須） | `CLOUDFLARE_API_TOKEN` | Cloudflare API トークン（権限：`Account` → `Cloudflare Pages` → `Edit`） |
| Secret（必須） | `CLOUDFLARE_ACCOUNT_ID` | Cloudflare の Account ID |
| Variable（任意） | `CLOUDFLARE_PAGES_PROJECT` | リポジトリ名と異なる Pages プロジェクト名を使う場合に指定 |

### オプション（`with:` パラメータ一覧）

| パラメータ | 既定値 | 説明 |
| :--- | :--- | :--- |
| `project_name` | 呼び出し元リポジトリ名 | Cloudflare Pages プロジェクト名 |
| `build_dir` | `dist` | デプロイ対象ディレクトリ（`out`, `build`, `.` など） |
| `working_directory` | `.` | モノレポ時のサブディレクトリ |
| `node_version` | `22` | 使用する Node.js バージョン |
| `package_manager` | `auto` | `auto` / `npm` / `pnpm` / `yarn` / `none` |
| `build_command` | `''` | カスタムビルドコマンド（空なら `build` スクリプトを実行） |
| `run_tests` | `true` | `test` スクリプトがあれば実行 |
| `run_lint` | `true` | `lint` スクリプトがあれば実行 |
| `run_typecheck` | `true` | `typecheck` スクリプトまたは `tsc --noEmit` を実行 |
| `production_branch` | リポジトリのデフォルトブランチ | Cloudflare Pages の本番ブランチ名 |
| `deploy` | `true` | `false` で検証のみ実行 |

### 応用例：モノレポや Next.js Static Export の場合

```yaml
jobs:
  cloudflare:
    uses: diOxOib-256/reusable-workflows/.github/workflows/deploy-cloudflare-pages.yml@main
    with:
      working_directory: apps/web
      build_dir: out
      project_name: my-next-app
    secrets: inherit
```
