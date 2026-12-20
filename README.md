# カラオケオートレコメンド

Skiley（Spotifyサードパーティサービス）のエクスポートデータから、カラオケで歌う曲をランダムに提案するアプリです。

## 概要

Skiley経由でエクスポートしたSpotifyの聴取データを読み込み、対象の楽曲から1曲または3曲をランダムに提案します。重複防止を有効にすると、提案済みの曲を候補から除外します。

## デモサイト

[カラオケオートレコメンドを試す](https://roflsunriz.github.io/karaoke-recommend/)

## 主な機能

### データインポート

- Skileyエクスポートデータの読み込み（ドラッグ&ドロップ対応）
- 3つのマージモード：完全置換、マージ1（既存データ保持）、マージ2（削除曲も反映）
- データ検証とエラーハンドリング

### 自動推薦

- ランダムレコメンド（1曲または3曲同時提案）
- 重複防止機能（既に提案済みの曲を除外）
- アニメーション効果付きの直感的なUI

### 楽曲リスト管理

- 全楽曲の一覧表示
- 曲名、アーティスト、アルバムで検索
- ソート機能（複数項目、昇順・降順）
- 楽曲選択機能（一括選択/個別選択）

### 履歴管理

- 推薦履歴の詳細表示
- 履歴のソート（新しい順、古い順、曲名、アーティスト順）
- 個別削除・全削除機能

### 詳細設定

- 重複防止設定の有効/無効切り替え
- 初期レコメンド対象の選択（全曲/未提案曲のみ）
- 提案表示件数の選択（1曲/3曲）
- データ管理機能

### データ永続化

- IndexedDBによるローカルストレージ
- オフライン動作対応
- 完全クライアントサイド（外部通信なし）

## 使用方法

1. **データ準備**: Skiley（Spotifyサードパーティサービス）を使ってSpotifyデータをエクスポート
2. **インポート**: エクスポートしたJSONファイルをアプリに読み込む
3. **設定**: 重複防止や提案表示件数を選ぶ
4. **推薦取得**: 自動推薦される楽曲を確認
5. **履歴管理**: 推薦履歴を確認・管理
6. **カラオケ**: 提案された楽曲をカラオケで歌う

### Skileyについて

Skileyは、Spotifyの聴取データを詳細に分析・エクスポートできるサードパーティサービスです。このアプリは、Skileyで出力されるJSONファイル形式のデータに対応しています。

## 技術スタック

- **フロントエンド**: React 19 + TypeScript
- **ビルドツール**: Vite
- **UI Components**: Material-UI + Tailwind CSS v4
- **ルーティング**: React Router v8
- **データ管理**: IndexedDB
- **状態管理**: React Context + useReducer
- **ホスティング**: GitHub Pages

## セットアップ

### 必要な環境

- Node.js 20.19以降の20系、または22.12以降（[Viteの要件](https://vite.dev/guide/#scaffolding-your-first-vite-project)）
- Bun（`package.json`の`packageManager`に記載した版）

### インストール

```bash
# リポジトリをクローン
git clone https://github.com/roflsunriz/karaoke-recommend.git
cd karaoke-recommend

# 依存関係をインストール
bun install

# 開発サーバーを起動
bun run dev
```

### ビルド

```bash
# 本番用ビルド
bun run build

# プレビュー
bun run preview

# GitHub Pagesにmainのコミットをデプロイ
bun run deploy
```

`bun run deploy` はローカルのビルド確認後、認証済みGitHub CLIを使って既存のGitHub Pages workflowを `main` 指定で起動します。公開したい変更は先にmainへ取り込みます。ローカルの未コミット変更は公開されません。実行結果の確認方法は [更新手順](how-to-update.md) を参照してください。

## プロジェクト構造

```
src/
├── components/          # 再利用可能なコンポーネント
│   ├── common/         # 共通UI部品（Icon、モーダル等）
│   └── Layout/         # レイアウトコンポーネント
├── pages/              # ページコンポーネント
│   ├── ImportPage.tsx  # データインポート
│   ├── ListPage.tsx    # 楽曲一覧
│   ├── RecommendPage.tsx # 推薦機能
│   ├── HistoryPage.tsx # 履歴管理
│   └── SettingsPage.tsx # 設定
├── context/            # React Context（状態管理）
├── types/              # TypeScript型定義
├── utils/              # ユーティリティ関数
│   └── indexedDB.ts    # データベース操作
└── assets/             # 静的アセット
```

## 開発

### スクリプト

```bash
bun run dev       # 開発サーバー起動
bun run build     # 本番ビルド
bun run preview   # ビルド結果のプレビュー
bun run lint      # Bunネイティブlintでコードチェック
bun run format:check # Bunネイティブformatの確認
bun run test      # インストール済みReact/DOMの描画互換性を確認
bun run deploy    # GitHub Pagesにデプロイ
```

### 主要な機能実装

- **状態管理**: React Context + useReducer による統一された状態管理
- **データ永続化**: IndexedDBに楽曲データと履歴を保存
- **マージ機能**: 完全置換・既存データ保持・削除曲の反映から選択
- **検索・フィルタ**: リアルタイム検索とソート機能
- **レスポンシブ**: モバイル・デスクトップ完全対応

### コントリビューション

1. このリポジトリをフォーク
2. feature ブランチを作成 (`git checkout -b feature/amazing-feature`)
3. 変更をコミット (`git commit -m 'Add amazing feature'`)
4. ブランチにプッシュ (`git push origin feature/amazing-feature`)
5. Pull Request を作成

## ライセンス

このプロジェクトはMITライセンスの下で公開されています。

## 開発者

[@roflsunriz](https://github.com/roflsunriz)

---

© roflsunriz - 2025 カラオケオートレコメンド - v1.5.0

## 依存更新の自動処理

更新PRの取り込みは、必要なCIチェックにすべて成功したものだけを対象に、毎月28日18:00（Asia/Tokyo）の月末処理で行います。

Dependabot は対象の依存関係を毎月28日00:00（Asia/Tokyo）に確認します。patch／minor 更新は PR のチェック（CI）が成功した後に自動で squash merge されます。CI の失敗ジョブは 1 回だけ再実行します。再失敗時は指定した lockfile を再生成し、CI を再実行します。major 更新も互換性を確認し、同じ月末処理で取り込みます。マージ後はデプロイ workflow を明示起動します。
