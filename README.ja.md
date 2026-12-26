# contrast-css

[English](README.md) | 日本語

白と黒だけでページを組み立てるCSSライブラリです。角丸、影、グラデーションは使わず、太い罫線と白黒の反転で強弱を付けます。CSSファイル1つで動き、依存はありません。

Reactで使う場合は [contrast-css-react](https://github.com/sh-sunfaded/contrast-css-react) があります。

## 導入

```sh
npm install contrast-css
```

```html
<link rel="stylesheet" href="node_modules/contrast-css/contrast.css">
```

CDNからも読み込めます。

```html
<link rel="stylesheet" href="https://unpkg.com/contrast-css@0.1.1/contrast.css">
```

## 使い方

ページを `ct-paper-white` と `ct-paper-black` で区切ります。中の文字や罫線の色は、背景に合わせて自動で切り替わります。

```html
<section class="ct-paper-white">
  <div class="ct-container">
    <p class="ct-label">LABEL</p>
    <h2 class="ct-h2">大見出し<span class="ct-em">反転強調</span></h2>
    <p class="ct-sub">階調は白黒の不透明度のみ。</p>
  </div>
</section>

<section class="ct-paper-black">
  <div class="ct-container">
    <div class="ct-rule"></div>
    <ul class="ct-rows">
      <li>上下太罫の1行リスト</li>
    </ul>
  </div>
</section>
```

## クラス一覧

| クラス | 役割 |
| --- | --- |
| `.ct-paper-white` / `.ct-paper-black` | 紙面トークン(背景・文字・罫・反転を一括定義) |
| `.ct-container` | 中央寄せコンテナ |
| `.ct-section` | セクション縦幅 |
| `.ct-grid-2` / `.ct-grid-4` | 2段 / 4段グリッド |
| `.ct-h1` / `.ct-h2` / `.ct-h3` | 見出し(serif極太・追い込み) |
| `.ct-label` | ラベル(mono・字間広) |
| `.ct-mono` | 等幅 |
| `.ct-ruby` | ルビ |
| `.ct-sub` | 副本文(不透明度0.6) |
| `.ct-rule` | 太罫(4px) |
| `.ct-frame` | 額縁(4px) |
| `.ct-outline` | 小枠(2px) |
| `.ct-rows` | 上下太罫の1行リスト |
| `.ct-pitch` | 左太罫ピッチ |
| `.ct-lined` | 細罫連続リスト |
| `.ct-em` | 反転強調スパン |
| `.ct-band` | タグライン帯 |
| `.ct-chip` / `.ct-badge` | チップ・バッジ(反転) |
| `.ct-pairs` | 対立ペアのリスト |
| `.ct-facts` | FACTS定義リスト |
| `.ct-table` | 枠付き表 |
| `.ct-input` / `.ct-select` / `.ct-textarea` | フォーム部品 |
| `.ct-btn` / `.ct-btn-solid` | ボタン(枠 / 反転) |
| `.ct-error` | エラー(唯一の例外色) |
| `.ct-reveal` | 出現演出(`.is-shown` で表示) |

例外の色は、エラー表示の赤(`#DC2626`)だけです。

## スクロールで表示する

`.ct-reveal` を付けた要素は、次のスクリプトを加えると、画面に入った時に一度だけフェードインします。スクリプトがないと表示されないので注意してください。

```js
const io = new IntersectionObserver(function (entries) {
  for (const e of entries) {
    if (e.isIntersecting) {
      e.target.classList.add("is-shown");
      io.unobserve(e.target);
    }
  }
}, { threshold: 0.15 });
document.querySelectorAll(".ct-reveal").forEach(function (el) {
  io.observe(el);
});
```

## ライセンス

[MIT](LICENSE)
