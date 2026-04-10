# プロジェクトコーディングルール - GitHub Copilot 指示書

## 🚫 **最重要な禁止事項**

**HTMLテキストコンテンツの自動補完を絶対に行わないでください**

- タグ内のテキスト、alt属性、placeholder、title属性等のテキスト部分は空で提案
- コード補完を行う場合は構造のみを提案すること。実際の文言は開発者が入力
- テキスト作成が必要と判断した場合は、一目でダミーテキストであるとわかるような内容（例: "サンプルテキスト", "ここに文章が入ります"）を提案すること

---

このプロジェクトは**FLOCSS（CSS設計手法）**と**モダンなJavaScript**を組み合わせた開発手法を採用しています。技術別のコーディングルールに従って開発支援を行ってください。

## 技術別ルール

### 🎨 **HTML/CSS設計**

詳細ルール: [css-html-coding-rules.md](css-html-coding-rules.md)

- **FLOCSS + BEM記法**によるCSS設計
- **リキッドレイアウト**でのレスポンシブ対応
- **SCSS**を活用した効率的なスタイリング
- **9つのレイヤー構成**（Reset, Base, Layout, Component, Project, Modifier, Utility, JavaScript, Status）

### ⚡ **JavaScript**

詳細ルール: [javascript-coding-rules.md](javascript-coding-rules.md)

- **ES2015+**のモダンなJavaScript
- **DOM操作**とパフォーマンス最適化
- **アクセシビリティ**対応
- **セキュリティ**への配慮

## 共通開発プリンシプル

### 🎯 **基本方針**

1. **保守性の重視**
   - 明確な命名規則とファイル構成
   - 適切なコメントとドキュメント
   - 責務の分離と単一責任原則

2. **パフォーマンス最適化**
   - 効率的なCSS設計（詳細度管理、重複排除）
   - 最適化されたJavaScript（不要なDOM操作回避）
   - リソースの最小化

3. **アクセシビリティ**
   - セマンティックHTML
   - 適切なARIA属性
   - キーボードナビゲーション対応

4. **互換性・レスポンシブ**
   - リキッドレイアウト
   - モバイルファースト設計
   - クロスブラウザ対応

### 🔧 **命名規則の連携**

CSSとJavaScriptの連携時の特別なルール：

```html
<!-- HTML -->
<button class="c-button js-modal-trigger" type="button">モーダルを開く</button>
```

```css
/* CSS: スタイリング用 */
.c-button {
  /* スタイル定義 */
}
```

```javascript
// JavaScript: 操作用
const trigger = document.querySelector(".js-modal-trigger");
```

- **CSS用クラス**: スタイリング専用（`c-`, `p-`, `l-`等）
- **JavaScript用クラス**: DOM操作専用（`js-`）
- **明確に分離**してそれぞれの責務を保つ

### 📁 **プロジェクト構成**

```
project/
├── .github/
│   ├── copilot-instructions.md      // このファイル（統合指示書）
│   ├── css-html-coding-rules.md     // CSS/HTML詳細ルール
│   └── javascript-coding-rules.md   // JavaScript詳細ルール
├── scss/                            // SCSS（CSS設計）
│   ├── base/, global/, component/   // FLOCSS構造
│   └── project/, layout/, reset/
├── js/                              // JavaScript
│   ├── main.js                      // エントリーポイント
│   ├── modules/                     // 機能別モジュール
│   └── utils/                       // ユーティリティ
└── index.html                       // HTML
```

### ⚠️ **全体的な禁止事項**

#### 🚫 **HTML補完の厳重な制限**

**最重要**: HTMLのテキストコンテンツの自動補完は絶対禁止

```html
<!-- 🚫 絶対禁止: テキストコンテンツの自動生成 -->
<h1>サンプルタイトル</h1>
<!-- ← テキスト生成禁止 -->
<p>ここに文章が入ります</p>
<!-- ← 文章生成禁止 -->
<button>クリック</button>
<!-- ← ボタンテキスト生成禁止 -->
<img alt="画像説明" />
<!-- ← alt文言生成禁止 -->

<!-- ✅ 許可: 空の構造のみ提案 -->
<h1></h1>
<p></p>
<button type="button"></button>
<img src="" alt="" />
```

#### その他の禁止事項

- **グローバル汚染**: グローバル変数の多用
- **責務混在**: CSS用クラスでJavaScript操作
- **直接的数値**: px単位の直接使用（rem/em推奨）
- **詳細度競合**: 不適切な詳細度上昇
- **セキュリティリスク**: XSS脆弱性のあるコード

### ✅ **コーディング時のチェック**

各技術の詳細チェック項目は個別ルールファイルを参照してください：

- [ ] 適切なプレフィックス・命名規則使用
- [ ] レスポンシブ・アクセシビリティ対応
- [ ] パフォーマンス・セキュリティ配慮
- [ ] 保守性・可読性の確保

## 参照

- 📋 [CSS/HTML設計ルール](css-html-coding-rules.md)
- ⚡ [JavaScriptルール](javascript-coding-rules.md)
- 📖 [README.md](../README.md) - プロジェクト概要

このルールに従って、高品質で保守性の高いコードの作成を支援してください。
