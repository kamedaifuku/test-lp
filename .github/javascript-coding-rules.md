# JavaScriptコーディングルール

このプロジェクトのJavaScriptコーディングにおける規約・ルールを定義します。以下のルールに従ってコーディング支援を行ってください。

## 基本方針

- **モダンなJavaScript（ES2015+）**の使用を推奨
- **可読性**と**保守性**を重視したコード設計
- **パフォーマンス**への配慮
- **Webアクセシビリティ**対応の考慮
- **セキュリティ**への配慮

## コーディング規約

### 変数・関数の命名規則

- **camelCase**を基本とする
- **定数**は`UPPER_SNAKE_CASE`
- **コンストラクタ関数**は`PascalCase`
- **命名は原則英語**。日本語コメントから類推される英語名を使用
- **2バイト文字は厳禁**。ローマ字は代替手段がない場合のみ許可

```javascript
// 変数
const userName = "example";
const API_BASE_URL = "https://api.example.com";

// 関数 (日本語コメントから類推)
// ユーザーデータを取得する処理
function getUserData() {
  /* */
}
const privateMethod = () => {
  /* */
};

// クラス
class UserManager {
  /* */
}

// 定数管理パターン
const CLASS_NAMES = {
  target: "js-modal-trigger",
  isActive: "is-active",
  isVisible: "is-visible",
};
```

### コードスタイル

- **インデント**: スペース2個
- **セミコロン**: 必須
- **クォート**: **原則シングルクォート（`'`）**を使用
- **末尾カンマ**: オブジェクト・配列で推奨

#### クォート使用ルール

```javascript
// 原則: シングルクォート
const message = "Hello, World!";
const apiUrl = "https://api.example.com";

// 例外: 文字列内にシングルクォートが含まれる場合
const message = "It's a beautiful day";
const contraction = "I can't do this";

// 例外: テンプレートリテラル内
const html = `<div class="example">It's working</div>`;
const template = `Hello, ${userName}! Welcome to our site.`;
```

```javascript
const config = {
  apiUrl: "https://api.example.com",
  timeout: 3000, // 末尾カンマ
};

const items = [
  "item1",
  "item2",
  "item3", // 末尾カンマ
];
```

## コメント・ドキュメント規約

### コメントスタイル

- **セクション区切り**: 装飾的なコメント行で明確に分離
- **日本語説明**: 推奨（必須ではない）
- **機能単位**: 処理のまとまりごとにコメント追加

```javascript
// --------------------------------------------------
// モーダル制御の処理
// --------------------------------------------------
class ModalController {
  // モーダルを開く処理
  openModal(element) {
    element.setAttribute("aria-hidden", false);
  }
}

// ----------------------------------------
// アコーディオンメニューの実装
// ----------------------------------------
const handleAccordion = () => {
  // 処理内容
};
```

## DOM操作・イベント処理

### セレクタ使用指針

- **CSS設計と連携**: `js-`プレフィックスのクラスを使用
- **スタイリング用クラス**は使用禁止
- **querySelector**系を推奨
- **配列化**: スプレッド演算子で NodeList を配列に変換
- **存在チェック**: 要素取得後は必ず存在確認

```javascript
// 推奨: JavaScript用クラス
const trigger = document.querySelector(".js-modal-trigger");
const elements = [...document.querySelectorAll(".js-target")];

// 存在チェック必須
if (elements.length === 0) return;

// 禁止: スタイリング用クラスの使用
const button = document.querySelector(".c-button"); // NG
```

### イベント処理

- **イベントデリゲーション**の活用
- **パッシブリスナー**の適切な使用
- **メモリリーク**の防止

```javascript
// イベントデリゲーション
document.addEventListener("click", (event) => {
  if (event.target.matches(".js-modal-trigger")) {
    // モーダル開く処理
  }
});

// パッシブリスナー
document.addEventListener("scroll", handleScroll, { passive: true });
```

## エラーハンドリング・デバッグ

### エラー処理

- **try-catch**の適切な使用
- **カスタムエラー**の定義
- **ログ出力**の統一

```javascript
try {
  const data = await fetchUserData();
  return data;
} catch (error) {
  console.error("User data fetch failed:", error);
  throw new Error(`データの取得に失敗しました: ${error.message}`);
}
```

### デバッグ・ログ

- **console.log**は本番環境で削除
- **開発環境**でのみデバッグ出力

```javascript
if (process.env.NODE_ENV === "development") {
  console.log("Debug info:", data);
}
```

## パフォーマンス・最適化

### 推奨事項

- **不要なDOM操作**の回避
- **requestAnimationFrame**の活用
- **デバウンス・スロットル**の適切な使用
- **遅延ローディング**の実装

```javascript
// デバウンス例
const debouncedSearch = debounce((query) => {
  performSearch(query);
}, 300);

// スロットル例
const throttledScroll = throttle(() => {
  updateScrollIndicator();
}, 16); // 約60fps
```

### 禁止事項

- **グローバル変数**の多用
- **eval()**の使用
- **document.write()**の使用
- **innerHTML**でのHTMLインジェクション

## セキュリティ対策

### 必須対応

- **XSS対策**: HTML文字列のサニタイズ
- **CSRF対策**: トークン検証
- **入力値検証**: バリデーション実装

```javascript
// XSS対策例
function sanitizeHTML(str) {
  const element = document.createElement("div");
  element.textContent = str;
  return element.innerHTML;
}

// 安全なHTML挿入
element.textContent = userInput; // innerHTML ではなく textContent
```

## ファイル構成・モジュール化

### 推奨構造

```
js/
├── main.js                 // メインエントリーポイント
├── modules/                // 機能別モジュール
│   ├── modal.js           // モーダル機能
│   ├── navigation.js      // ナビゲーション
│   └── form-validation.js // フォームバリデーション
├── utils/                 // ユーティリティ関数
│   ├── dom.js            // DOM操作関連
│   ├── ajax.js           // 通信関連
│   └── helpers.js        // 汎用ヘルパー
└── config/                // 設定ファイル
    └── constants.js       // 定数定義
```

### モジュール設計

- **ES6 Modules**の使用推奨
- **単一責任原則**の遵守
- **依存関係**の明確化

```javascript
// modules/modal.js
export class ModalController {
  static CLASS_NAMES = {
    modal: "js-modal",
    trigger: "js-modal-trigger",
    isOpen: "is-open",
  };

  constructor(modalElement) {
    this.modal = modalElement;
    this.initEventListener();
  }

  initEventListener() {
    // イベント処理の初期化
  }
}

// main.js
import { ModalController } from "./modules/modal.js";

// インスタンス生成の保護
const initModal = () => {
  const modals = [...document.querySelectorAll(".js-modal")];
  if (modals.length === 0) return null;

  return modals.map((modal) => {
    try {
      return new ModalController(modal);
    } catch (error) {
      console.error(
        `[ModalController]インスタンスの生成に失敗: ${error.message}`,
      );
      return null;
    }
  });
};
```

## クラス設計パターン

### 推奨パターン

- **static定数**: クラス内で設定値を管理
- **初期化メソッド**: `init*`パターンでの初期設定
- **要素存在チェック**: 処理開始前の必須確認
- **エラー保護**: try-catchでのインスタンス生成保護

```javascript
class ComponentController {
  static CLASS_NAMES = {
    target: "js-component",
    isActive: "is-active",
  };

  static DEFAULT_OPTIONS = {
    duration: 300,
    easing: "ease-in-out",
  };

  constructor(element, options = {}) {
    // 設定のマージ
    this.options = {
      ...ComponentController.DEFAULT_OPTIONS,
      ...options,
    };

    this.element = element;
    this.initEventListener();
  }

  initEventListener() {
    // イベントリスナーの初期設定
  }
}

// 一括初期化パターン
const initComponent = () => {
  const elements = [...document.querySelectorAll(".js-component")];
  if (elements.length === 0) return null;

  const instances = elements.map((element) => {
    try {
      return new ComponentController(element);
    } catch (error) {
      console.error(`[ComponentController]: ${error.message}`);
      return null;
    }
  });

  return instances.filter((instance) => instance !== null);
};
```

## アクセシビリティ対応

### 必須実装

- **ARIA属性**の適切な設定
- **キーボードナビゲーション**対応
- **スクリーンリーダー**への配慮

```javascript
// ARIA属性の動的変更
function toggleModal(isOpen) {
  modal.setAttribute("aria-hidden", !isOpen);
  trigger.setAttribute("aria-expanded", isOpen);
}

// キーボード対応
document.addEventListener("keydown", (event) => {
  if (event.key === "Escape" && modalIsOpen) {
    closeModal();
  }
});
```

## ブラウザ対応・互換性

### 対応ブラウザ

- **Chrome**: 最新版
- **Firefox**: 最新版
- **Safari**: 最新版
- **Edge**: 最新版（Chromium版）

### ポリフィル・フォールバック

必要に応じて以下を検討：

- **Intersection Observer API** のポリフィル
- **fetch API** のポリフィル
- **古いブラウザ**向けのフォールバック実装

## テスト・デバッグ

### 推奨事項

- **ユニットテスト**の実装
- **統合テスト**の実装
- **エラー境界**の設定

### デバッガー活用

- **ブラウザ開発者ツール**の活用
- **breakpoint**の適切な設定
- **パフォーマンス測定**の実施

このルールに従って、保守性が高く、パフォーマンス、セキュリティ、アクセシビリティに配慮したJavaScriptコードの作成を支援してください。
