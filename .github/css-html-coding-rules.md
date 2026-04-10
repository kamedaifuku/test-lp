# HTML/CSS設計コーディングルール

このプロジェクトは**FLOCSS（CSS設計手法）**をベースにカスタマイズされたCSS設計ルールを採用しています。以下のルールに従ってコーディング支援を行ってください。

## 基本方針

- **FLOCSS**をベースにした独自のCSS設計手法
- **BEM記法**を採用したクラス命名規則
- **リキッドレイアウト**によるレスポンシブ対応
- **Webアクセシビリティ**への配慮
- **SCSS**を使用した効率的なスタイリング

## HTML・PHP補完制御

### コンテンツ補完制限

実際のデザイン指示書や仕様書で定義されたテキストの使用を優先するため、以下のテキスト補完を禁止します：

#### 🚫 **禁止事項**

```html
<!-- 禁止: テキストコンテンツの自動生成 -->
<h1></h1>
<!-- ← 空のまま構造のみ提案 -->
<p></p>
<!-- ← テキスト部分は補完しない -->
<button type="button"></button>
<!-- ← ボタンテキストも自動生成禁止 -->

<!-- 禁止: 属性値のテキスト自動生成 -->
<img src="image.jpg" alt="" />
<!-- ← alt は空で提案 -->
<a href="#" title=""></a>
<!-- ← title も空で提案 -->
<input type="text" placeholder="" />
<!-- ← placeholder も空で提案 -->
```

#### ✅ **許可事項**

```html
<!-- 許可: 構造的な要素・属性 -->
<div class="c-button"></div>
<!-- ← class名は構造的なので許可 -->
<section id="main-content"></section>
<!-- ← ID名も構造的なので許可 -->
<div data-category="news"></div>
<!-- ← 技術的なdata-*属性は許可 -->

<!-- 許可: HTMLコメント -->
<!-- セクション: ヒーローエリア -->
<!-- ← 説明コメントは許可 -->
```

### PHP命名規約

#### 変数・関数名

- **snake_case**を採用
- **先頭は英語**、**ローマ字は最小限**
- **意味のある名前**を使用

```php
// 推奨: スネークケース
$user_data = getUserData();
$post_list = getPostList();
$form_validation = validateForm($input_data);

// 関数名もスネークケース
function get_user_profile($user_id) {
    return $user_profile;
}

function validate_email_format($email) {
    // バリデーション処理
}

// 配列・連想配列
$blog_posts = [];
$contact_info = [
    'email' => 'example@example.com',
    'phone' => '03-1234-5678'
];
```

## クラス命名規則

### 基本文法

```html
<!-- HTML -->
<div class="p-block-name_element-name m-modifier"></div>
```

```css
/* CSS セレクタ */
.p-block-name_element-name:where(.m-modifier) {
  /* スタイル */
}
```

### ルール詳細

- **Block, Element名**: ケバブケース（例: `block-name`, `element-name`）
- **Block と Element の区切り**: アンダースコア1つ（`_`）
- **Modifier**: 別クラスとして分離し、`:where()`で詳細度を管理
- **ネスト**: 原則2段階（子・孫要素）まで

## レイヤー構成と命名規則

### 1. Reset

- リセットCSS（現在: `@acab/reset.css`使用）
- プレフィックス: なし

### 2. Base

- サイト全体の基本設定
- SCSS変数・関数・mixin
- `:root`のCSS変数、`body`の基本スタイル
- ファイル例: `_functions.scss`, `_mixin.scss`, `_colors.scss`, `_fonts.scss`

### 3. Layout (`l-`)

- 各ページの基本構造
- 原則各ページに1つのユニークな要素
- 見栄えではなく配置のみを定義
- 例: `l-body-wrapper`, `l-header`, `l-main`, `l-footer`
- IDセレクタも許容（`:where(#foo)`で詳細度管理）

### 4. Component (`c-`)

- 再利用可能な最小単位の機能
- ボタン、見出し、画像、シンプルなグリッド構造など
- 色やサイズは可変性を重視
- 例: `c-button`, `c-card`, `c-nav`
- 子要素: `c-button_text`, `c-card_title`

### 5. Project (`p-`)

- ページ・セクション固有のパターン
- Componentや子Projectを格納
- 各パーツの配置やサイズを定義
- 例: `p-hero`, `p-news`, `p-contact`
- 子要素: `p-hero_title`, `p-news_item`

### 6. Modifier (`m-`)

- Component・Projectのバリエーション作成
- **単独でのスタイリング禁止**
- 必ず親クラスとセットで使用
- 例: `m-large`, `m-primary`, `m-hidden`
- 使用例: `.c-button:where(.m-large)`

### 7. Utility (`u-`)

- 細かい調整用（多用厳禁）
- 単一のスタイルを指定
- Element・Modifierは持たない
- 例: `u-margin-sm`, `u-text-center`

### 8. JavaScript (`js-`)

- JavaScript用の識別セレクタ
- **スタイリングには使用しない**
- 例: `js-modal-trigger`, `js-scroll-target`

### 9. Status (`is-`)

- 要素の状態を表す
- Component・Projectとセットで使用
- 例: `is-active`, `is-open`, `is-hidden`
- 使用例: `.p-modal.is-open`

## リキッドレイアウト・レスポンシブ対応

### 基本方針

- **rem単位**をベースとする（px単位は原則使用禁止）
- `clamp()`関数でViewportに応じたサイズ調整
- `:root`にベースサイズを定義し、`calc()`で乗算
- 文字サイズに連動する箇所は`em`単位を使用

### CSS変数の設定例

```css
:root {
  /* PC版: ブレークポイント768px、コンテンツ幅1440px想定 */
  --liquid-size-pc: clamp(0.5rem, 1.19vw - 0.071rem, 1rem);
  /* SP版: 最小幅320px、デザイン幅430px想定 */
  --liquid-size-sp: clamp(0.75rem, 3.636vw + 0.023rem, 1rem);

  /* デフォルトはPC版 */
  --liquid-size: var(--liquid-size-pc);
}

@media (width < 768px) {
  :root {
    --liquid-size: var(--liquid-size-sp);
  }
}
```

### ブレークポイント指針

- **メインブレークポイント**: `768px`（PC↔SPの境界）
- **メディアクエリ記法**: `@media (width < 768px)` を推奨
- **追加ブレークポイント**:
  - タブレット: `@media (width >= 768px) and (width < 1024px)`
  - 大画面: `@media (width >= 1440px)`
- **Container Query**も積極的に活用推奨

## SCSS関数の使用

### 必須関数

1. **`rem($px)`**: px値をrem値に変換（1rem=16px基準）

   ```scss
   font-size: rem(24); // -> 1.5rem
   ```

2. **`em($px, $base: 16)`**: em値を計算

   ```scss
   margin: em(20, 16); // -> 1.25em
   ```

3. **`clampWithPxToRem($min, $max, $min-vw, $max-vw)`**: clamp関数生成

   ```scss
   font-size: clampWithPxToRem(14, 18, 768, 1440);
   // -> clamp(0.875rem, 0.595vw + 0.446rem, 1.125rem)
   ```

4. **`liquid($px, $type: "base")`**: ベースサイズとの乗算
   ```scss
   padding: liquid(32); // -> calc(var(--liquid-size) * 2)
   margin: liquid(16, "pc"); // -> calc(var(--liquid-size-pc) * 1)
   ```

## コーディング時の注意事項

### 必須チェック項目

- [ ] 適切なプレフィックスを使用しているか
- [ ] BEM記法に従った命名になっているか
- [ ] Modifierは`:where()`で詳細度を管理しているか
- [ ] px単位ではなくrem/em単位を使用しているか
- [ ] リキッドレイアウト対応ができているか
- [ ] アクセシビリティに配慮されているか

### 推奨事項

- ComponentとProjectは再利用性を考慮する
- Utilityクラスの多用は避ける
- JavaScript用クラスとスタイル用クラスを分離する
- メディアクエリは`width < 768px`の形式を使用する
- カスタムプロパティ（CSS変数）を積極的に活用する

### 禁止事項

- px単位での直接指定
- Modifierクラスの単独使用
- JavaScript用クラスでのスタイリング
- ネスト3段階以上の深い構造
- 詳細度の不適切な上昇

## ファイル構成

```
scss/
├── style.scss              // メインファイル（全体のエントリーポイント）
├── base/                   // SCSS基本設定（CSS出力なし、@use専用）
│   ├── _colors.scss        // 色定義（SCSS変数）
│   ├── _contents-sizes.scss // コンテンツサイズ定義
│   ├── _fonts.scss         // フォント定義
│   ├── _functions.scss     // SCSS関数（rem, liquid等）
│   ├── _mixin.scss         // mixin（メディアクエリ等）
│   ├── _z-index.scss       // z-index値管理
│   └── _index.scss         // ディレクトリインデックス
├── global/                 // CSS全体の基本設定（CSS出力あり）
│   ├── _css-vars.scss      // CSS変数（:root）
│   ├── _elements-default.scss // HTML要素の基本スタイル
│   ├── _root-and-body.scss // :rootとbodyの設定
│   ├── _hidden-reCaptcha.scss // reCAPTCHA非表示化
│   └── _index.scss         // ディレクトリインデックス
├── reset/                  // リセットCSS
│   ├── _reset.scss         // リセットCSSファイル
│   └── _index.scss         // ディレクトリインデックス
├── layout/                 // レイアウト構造（l-プレフィックス）
│   ├── _layout.scss        // 基本レイアウト構造
│   └── _index.scss         // ディレクトリインデックス
├── component/              // 再利用可能なコンポーネント（c-プレフィックス）
│   ├── _c-footer.scss      // フッターコンポーネント
│   ├── _c-global-nav.scss  // グローバルナビゲーション
│   ├── _c-hamburger.scss   // ハンバーガーメニュー
│   ├── _c-header.scss      // ヘッダーコンポーネント
│   └── _index.scss         // ディレクトリインデックス
├── project/                // ページ・セクション固有（p-プレフィックス）
│   ├── _index.scss         // ディレクトリインデックス
│   └── top/                // トップページ用（ページ単位でディレクトリ作成）
│       ├── _index.scss     // ページインデックス
│       └── _p-top-*.scss   // セクション別ファイル（例：_p-top-news.scss）
└── utility/                // ユーティリティクラス（必要に応じて作成）
    ├── _u-*.scss           // 個別ユーティリティファイル
    └── _index.scss         // ディレクトリインデックス
```

### ファイル構成のルール

#### `_index.scss`について

- 各ディレクトリに必須で作成
- 同じディレクトリ内の全SCSSファイルをインデックス
- 外部からは個別ファイルではなく必ず`_index.scss`経由でアクセス
- `@use`(\_@forward)で参照する際の統一インターフェース

#### base/ vs global/ の使い分け

- **base/**: SCSS設定層（@use利用、CSS出力なし）
- **global/**: CSS出力層（実際のスタイル定義）
- CSS重複出力を回避するため明確に分離

#### project/内の構造ルール

- **ページ単位**でディレクトリ作成（例：`top/`, `about/`, `contact/`）
- SCSSファイルは**ブロック単位**で作成
- 複数ページサイトの場合、ページ名プレフィックス付与
  - 例：`_p-top-news.scss`, `_p-about-company.scss`
- 複雑な構成では機能単位での分割も検討
- 長大なLP等ではセクション単位での分割も可

## 開発フロー・実装順序

### 推奨実装順序

1. **Layout構造の確定** → `l-`クラス
2. **Component基盤作成** → `c-`クラス （ボタン、カード等）
3. **Project実装** → `p-`クラス（セクション固有）
4. **Modifier追加** → `m-`クラス（バリエーション）
5. **Utility微調整** → `u-`クラス（最小限）

### エラー対応

- クラス名の重複検出時は上位レイヤーを優先
- 詳細度が高すぎる場合は`:where()`の追加を提案
- px単位使用時はrem/em単位への変換を提案

### パフォーマンス配慮

- 不要なネストの回避（2段階まで）
- CSS変数の効率的な使用
- 重複するスタイルのComponent化を推奨

このルールに従って、保守性が高く、アクセシブルで、レスポンシブなスタイルシートの作成を支援してください。
