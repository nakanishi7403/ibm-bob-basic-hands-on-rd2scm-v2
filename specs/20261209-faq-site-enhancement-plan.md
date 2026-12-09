# 実装計画書: FAQサイト機能追加（Bob画像・テーマカラー・ダークテーマ）

## 基本情報

* 仕様書: 20261209-faq-site-enhancement-spec.md
* 作成日時: 2026-12-09T15:00:52+09:00
* 更新日時: 2026-12-09T15:15:26+09:00
* 作成者:
* ステータス: Approved

## 変更ファイル一覧

| ファイル                    | 変更種別 | 変更概要                                                      |
| ----------------------- | ------ | --------------------------------------------------------- |
| `faq-site/bob.svg`      | 新規作成  | ルートの `bob.svg` をコピー                                        |
| `faq-site/index.html`   | 修正     | Bob画像・リンクのHTML追加、CSS変数によるテーマカラー変更、ダークテーマCSS追加、テーマ切り替えJS追加 |

## 実装手順

### サブタスク 1: bob.svg を faq-site/ にコピー

**Intent:** `faq-site/index.html` から `./bob.svg` で参照できるようにする。

**Expected Outcomes:** `faq-site/bob.svg` が存在し、`index.html` から相対パスで参照できる。

**Todo List:**
1. `bob.svg`（ルート）を `faq-site/bob.svg` にコピーする

**Relevant Context:** `bob.svg` はワークスペースルートに存在する。コピー元: `c:\source\repos\ibm-bob-basic-hands-on-rd2scm-v2\bob.svg`

**Status:** [x] done

---

### サブタスク 2: CSS変数の導入とテーマカラーの変更

**Intent:** 既存のカラーハードコードをCSS変数（`--color-*`）に置き換え、テーマ切り替えの基盤を作る。同時にアクセントカラーを `#0f62fe` に統一する。

**Expected Outcomes:**
- `<style>` 内に `:root` のCSS変数定義が追加されている
- `[data-theme="dark"]` のCSS変数定義が追加されている
- `@media (prefers-color-scheme: dark)` のCSS変数定義が追加されている
- 既存の色ハードコード（`#1f2328`, `#3b82d4` など）がCSS変数参照に変わっている

**Todo List:**
1. `<style>` タグの先頭に `:root { ... }` のCSS変数を追加する（ライトテーマ用）
2. `:root` 内で以下の変数を定義する:
   - `--color-bg: #ffffff`
   - `--color-text: #1f2328`
   - `--color-accent: #0f62fe`
   - `--color-border: #e5e7eb`
   - `--color-muted: #57606a`
   - `--color-search-bg: #f7f8fa`
   - `--color-icon-bg: #e5e7eb`
   - `--color-icon-arrow: #57606a`
   - `--color-answer-strong: #1f2328`
3. `[data-theme="dark"]` と `@media (prefers-color-scheme: dark)` の両方で同じダーク用変数を定義する:
   - `--color-bg: #161616`
   - `--color-text: #f4f4f4`
   - `--color-accent: #0f62fe`（同じ）
   - `--color-border: #393939`
   - `--color-muted: #c6c6c6`
   - `--color-search-bg: #262626`
   - `--color-icon-bg: #393939`
   - `--color-icon-arrow: #c6c6c6`
   - `--color-answer-strong: #f4f4f4`
4. 既存スタイルのカラーハードコードをCSS変数参照に置き換える
5. ヘッダー背景を `background: linear-gradient(to right, #0f62fe, #a56eff)` に変更する

**Relevant Context:**
- 変更対象CSSプロパティ: `body`（`color`, `background-color`）、`header`（`background-color`）、`.faq-category h2`（`color`）、`.faq-item`（`border-bottom`）、`.faq-question`（`color`）、`.faq-question:hover`（`color`）、`.faq-question:focus-visible`（`outline`）、`.faq-icon`（`background-color`）、`.faq-icon::after`（`border-color`）、`.faq-question[aria-expanded="true"] .faq-icon`（`background-color`）、`.faq-answer-inner`（`color`）、`.faq-answer-inner strong`（`color`）、`.search-box input`（`color`, `background-color`, `border-color`）、`.search-box input:focus`（`border-color`, `background-color`）、`.no-results`（`color`）、`footer`（`color`, `border-top`）

**Status:** [x] done

---

### サブタスク 3: ヘッダーへのBob画像・リンクの追加とレイアウト調整

**Intent:** ヘッダーにBob画像（`./bob.svg`）とIBMへのリンクを追加し、ヘッダーレイアウトを左右配置に変更する。

**Expected Outcomes:**
- ヘッダー左にBob画像（リンク付き）が表示される
- Bob画像クリックで `https://www.ibm.com/products/bob` が別タブで開く
- ヘッダー中央に「Bob FAQ」タイトルが残る（または左揃えに調整）

**Todo List:**
1. `<header>` のHTMLを以下の構成に変更する:
   ```html
   <header>
     <a class="header-logo" href="https://www.ibm.com/products/bob" target="_blank" rel="noopener noreferrer">
       <img src="./bob.svg" alt="Bob" height="40">
     </a>
     <h1>Bob FAQ</h1>
     <button class="theme-toggle" id="theme-toggle" aria-label="テーマ切り替え">🌙</button>
   </header>
   ```
2. `header` のCSSを `display: flex; align-items: center; justify-content: space-between;` に変更する
3. `.header-logo` のCSSを追加する（`line-height: 0;` でズレを防ぐ）
4. `.theme-toggle` のCSSを追加する（ボタンスタイル、背景なし、カーソルポインター）
5. レスポンシブ（スマートフォン）でヘッダーが崩れないよう調整する

**Relevant Context:** 現在の `header` は `text-align: center` の単純な構成。変更後は flex レイアウトに変える。

**Status:** [x] done

---

### サブタスク 4: ダークテーマ切り替えJSの追加

**Intent:** トグルボタンでライト/ダークテーマを切り替え、`localStorage` で状態を永続化する。デフォルトはライトテーマとする。

**Expected Outcomes:**
- ページ初期表示時はライトテーマで表示される（`localStorage` に値がない場合）
- `localStorage` に保存済みのテーマがある場合はそちらを優先する
- トグルボタンをクリックすると `<html data-theme>` が切り替わり、ボタンアイコンが変わる
- ページリロード後もテーマが維持される

**Todo List:**
1. 既存の `<script>` タグ内（FAQアコーディオンJSの後）にテーマ切り替えJSを追加する
2. 以下のロジックを実装する:
   ```
   - localStorage から 'faq-theme' を読む
   - なければ 'light' をデフォルトとして使用する
   - <html> に data-theme 属性を設定
   - ボタンアイコンを現在のテーマに合わせて更新（ダーク→☀️、ライト→🌙）
   - トグルボタンクリック時: テーマを反転させ、data-theme と localStorage を更新し、ボタンアイコンを更新
   ```

**Relevant Context:** `<script>` タグは `faq-site/index.html` の `</body>` 直前にある。CSS変数（サブタスク2）が完了している必要がある。

**Status:** [x] done

---

## GUI実装

* 対象コンポーネント: `faq-site/index.html`（HTML/CSS/JSをすべて含む単一ファイル）
* テーマ管理: CSS変数（`:root` / `[data-theme="dark"]`）+ `data-theme` 属性
* 状態管理: `localStorage`（キー: `faq-theme`）
* 画面遷移: なし（1ページ完結）
* レスポンシブ対応: ヘッダーのflexレイアウトをレスポンシブに対応

## テストの追加・更新

自動テストなし。以下を手動確認する。

- `faq-site/index.html` をブラウザで直接開き、ヘッダーにBob画像とグラデーション背景が表示されることを確認
- Bob画像クリックで外部リンクが別タブで開くことを確認
- アクセントカラー（ホバー・フォーカス・展開アイコン）が `#0f62fe` になっていることを確認
- ダークテーマトグルボタンを押してテーマが切り替わることを確認
- ページリロード後もテーマが維持されることを確認
- 初回表示時（localStorage未設定）はライトテーマで表示されることを確認
- 既存FAQ機能（検索・アコーディオン）が正常に動作することを確認
- スマートフォン幅でヘッダーレイアウトが崩れないことを確認

## 検証計画

1. ブラウザで `faq-site/index.html` を開き、ヘッダーが正常に表示されることを確認
2. Bob画像のリンクが機能することを確認（`target="_blank"` で別タブ）
3. テーマカラーの変更を目視確認（グラデーション・アクセントカラー）
4. ダークテーマ切り替えの動作確認
5. `localStorage` によるテーマ永続化の確認（リロード後）
6. OSダークモード設定との連動を確認
7. 既存機能の回帰確認（検索・アコーディオン）
8. スマートフォン幅（例: 375px）でのレイアウト確認

## 移行・ロールバック

- ロールバックは `faq-site/index.html` と `faq-site/bob.svg` を git で元に戻す
- `bob.svg` のコピーは新規追加のため削除するだけ

## 未解決事項

- なし
