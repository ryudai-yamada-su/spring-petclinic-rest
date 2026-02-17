# Mermaid から draw.io への変換について

このリポジトリには、README.md に記載されている Mermaid 形式のダイアグラムを draw.io (diagrams.net) にインポート可能な XML 形式に変換したファイルが含まれています。

## 📁 利用可能なファイル

### 1. issue-driven-development-workflow.drawio
**説明**: Issue Driven Development の詳細なワークフローを示す図  
**元のファイル**: README.md (行 220-293)  
**内容**: Phase 1-6 の各工程における Issue 作成、ドキュメント作成、PR、レビュー、承認、マージの詳細なフロー

### 2. phase-workflow.drawio
**説明**: 工程別ワークフローの概要を示す簡潔な図  
**元のファイル**: README.md (行 309-325)  
**内容**: Phase 1-6 の工程間の依存関係とIssue間の参照関係

## 🚀 draw.io での開き方

### オンライン版 (app.diagrams.net)

1. [https://app.diagrams.net/](https://app.diagrams.net/) にアクセス
2. "Open Existing Diagram" をクリック
3. "Open from" で "Device" を選択
4. `.drawio` ファイルを選択してアップロード
5. 図が表示されます

### デスクトップ版

1. draw.io デスクトップアプリをインストール
   - Windows: [Microsoft Store](https://www.microsoft.com/store/apps/9MVVSZK43QQW)
   - macOS: [Mac App Store](https://apps.apple.com/app/drawio/id1391771634)
   - Linux: [公式サイト](https://github.com/jgraph/drawio-desktop/releases)
2. アプリを起動
3. "File" → "Open" から `.drawio` ファイルを選択
4. 図が表示されます

### VS Code 拡張機能

1. VS Code で "Draw.io Integration" 拡張機能をインストール
2. `.drawio` ファイルを VS Code で開く
3. 自動的に図が表示され、編集可能になります

## ✏️ 編集と保存

draw.io で図を編集した後:

1. "File" → "Save" で保存
2. 変更された `.drawio` ファイルは引き続き Git で管理できます
3. テキストベースの XML 形式なので、差分確認も可能です

## 📤 エクスポート形式

draw.io から以下の形式にエクスポート可能:

- **PNG**: プレゼンテーションやドキュメントに埋め込み
- **SVG**: ベクター形式で高品質な表示
- **PDF**: 印刷用
- **JPEG**: 画像として保存
- **XML**: draw.io 形式のバックアップ

エクスポート方法:
1. "File" → "Export as" を選択
2. 希望の形式を選択
3. オプションを設定して保存

## 🔄 Mermaid から draw.io への変換理由

### Mermaid の利点
- ✅ Markdown に埋め込み可能
- ✅ テキストベースで Git 差分が分かりやすい
- ✅ GitHub で自動レンダリング
- ✅ コードとして管理しやすい

### draw.io の利点
- ✅ ビジュアルエディタで直感的に編集
- ✅ 豊富な図形とスタイリングオプション
- ✅ 細かいレイアウト調整が可能
- ✅ 複雑な図でも扱いやすい
- ✅ プレゼンテーション用の高品質なエクスポート

### 両方を提供する利点
1. **柔軟性**: 用途に応じて最適な形式を選択
2. **アクセシビリティ**: GitHub でも draw.io でも閲覧可能
3. **編集の容易性**: ビジュアル編集が必要な場合に draw.io を使用
4. **バージョン管理**: 両方とも Git で管理可能

## 📋 使い分けのガイドライン

### Mermaid を使用する場合
- GitHub 上で直接閲覧したい
- コードレビューで差分を確認したい
- シンプルな図で十分
- Markdown ドキュメントに統合したい

### draw.io を使用する場合
- 詳細なレイアウト調整が必要
- プレゼンテーション資料として使用
- 複雑な図を視覚的に編集したい
- 図形のスタイルを細かくカスタマイズしたい
- PNG/SVG/PDF 形式でエクスポートが必要

## 🔧 技術的な詳細

### ファイル形式
- `.drawio` ファイルは XML ベースのテキストファイル
- `<mxfile>` ルート要素を持つ構造
- Git で差分管理可能
- 圧縮されていないため、テキストエディタでも確認可能

### 互換性
- draw.io (diagrams.net) の最新バージョンと互換
- VS Code 拡張機能でも開ける
- オフラインでも編集可能

## 🤝 貢献

これらの draw.io ファイルの改善提案は歓迎します：

1. ファイルを draw.io で開く
2. 必要な修正を加える
3. 保存してコミット
4. Pull Request を作成

## 📞 サポート

質問や問題がある場合:
- draw.io の使い方: [公式ドキュメント](https://www.diagrams.net/doc/)
- このリポジトリの Issue で質問

## 🙏 参考リンク

- [draw.io 公式サイト](https://www.diagrams.net/)
- [draw.io GitHub リポジトリ](https://github.com/jgraph/drawio)
- [Mermaid 公式ドキュメント](https://mermaid.js.org/)
- [Mermaid Live Editor](https://mermaid.live/)
