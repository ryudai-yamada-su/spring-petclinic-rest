# Mermaid から draw.io への変換 - クイックリファレンス

## 🎯 概要

このプロジェクトでは、README.md に記載されている Mermaid 形式のダイアグラムを、draw.io (diagrams.net) にインポート可能な XML 形式に変換しました。

## 📁 変換されたファイル

| ファイル名 | 説明 | 元のMermaid図 |
|-----------|------|-------------|
| `issue-driven-development-workflow.drawio` | Issue Driven Development の詳細ワークフロー | README.md 行220-293 |
| `phase-workflow.drawio` | 工程別ワークフローの概要 | README.md 行309-325 |

## 🚀 使い方

### 方法1: オンライン (最も簡単)

1. https://app.diagrams.net/ にアクセス
2. "Open Existing Diagram" をクリック
3. `.drawio` ファイルをドラッグ&ドロップ
4. 編集・閲覧が可能

### 方法2: VS Code

1. VS Code で "Draw.io Integration" 拡張機能をインストール
2. `.drawio` ファイルをクリック
3. 自動的に図が表示される

### 方法3: デスクトップアプリ

1. https://www.diagrams.net/ からアプリをダウンロード
2. インストール後、`.drawio` ファイルを開く

## 📥 エクスポート可能な形式

draw.io から以下の形式にエクスポート可能:

- **PNG** - プレゼンテーションや文書用
- **SVG** - ベクター形式（拡大しても綺麗）
- **PDF** - 印刷用
- **JPEG** - 画像として保存

## 💡 なぜ両方の形式を提供？

### Mermaid の利点
- ✅ GitHubで自動表示
- ✅ テキストベースで差分管理が容易
- ✅ Markdownに埋め込み可能

### draw.io の利点
- ✅ ビジュアルエディタで直感的に編集
- ✅ 細かいレイアウト調整が可能
- ✅ 高品質なエクスポート（PNG、PDF等）
- ✅ プレゼンテーション向け

## 📖 詳細情報

より詳しい情報は [DRAWIO_GUIDE.md](DRAWIO_GUIDE.md) を参照してください。

## ✅ 確認済み事項

- [x] XML形式の妥当性を検証済み
- [x] draw.io でインポート可能な形式
- [x] 日本語テキストが正しく表示される
- [x] 全てのノードと矢印が含まれている
- [x] 色分けが元のMermaid図と一致

## 🔗 関連リンク

- [draw.io 公式サイト](https://www.diagrams.net/)
- [Mermaid 公式サイト](https://mermaid.js.org/)
- README.md - 元のMermaid図を確認
