# CSS 逆引きマニュアル

---

- [フォント](#フォント)
  - [文字詰めするには](#文字詰めするには)
  - [極太にするには](#極太にするには)

---

## フォント

### 文字詰めするには

対応した日本語フォントでは、`font-feature-settings: "palt"` を指定する。

<p style="font-family: 'Noto Serif JP';font-size:40px;">美しい日本語</p>

<p style="font-family: 'Noto Serif JP';font-size:40px;font-feature-settings: 'palt'">美しい日本語</p>

```css
font-feature-settings: "palt";
```

`palt` のあとに`1`などを追加する説明をするサイトもあるが、実際は`palt`を置くだけで文字詰めは有効になる。
`1`や`on`は明示的な「有効」の意味で、これを`0`や`off`にすると無効になる。

- [font-feature-settings プロパティ (CSS)](https://developer.mozilla.org/ja/docs/Web/CSS/Reference/Properties/font-feature-settings)
- [Registered Features: Descriptions and Implementations (p – t)](https://learn.microsoft.com/en-ca/typography/opentype/spec/features_pt#tag-palt)

palt による文字詰めは、フォント自身が持っている文字間情報によるもので、どのように処理されるかはフォントによる。
またユーザーが指定できるのはオンかオフのみで、文字間を微調整することはできない。

### 極太にするには

対応しているフォントでは、`font-weight` に以下を指定できる。

- `font-weight: 200` : ExtraLight
- `font-weight: 300` : Light
- `font-weight: 400` : Regular
- `font-weight: 500` : Medium
- `font-weight: 600` : SemiBold
- `font-weight: 700` : Bold
- `font-weight: 900` : Black

<p style="font-family: 'Noto Serif JP';font-size:40px;font-weight: 200">美しい日本語</p>
<p style="font-family: 'Noto Serif JP';font-size:40px;font-weight: 300">美しい日本語</p>
<p style="font-family: 'Noto Serif JP';font-size:40px;font-weight: 400">美しい日本語</p>
<p style="font-family: 'Noto Serif JP';font-size:40px;font-weight: 500">美しい日本語</p>
<p style="font-family: 'Noto Serif JP';font-size:40px;font-weight: 600">美しい日本語</p>
<p style="font-family: 'Noto Serif JP';font-size:40px;font-weight: 700">美しい日本語</p>
<p style="font-family: 'Noto Serif JP';font-size:40px;font-weight: 800">美しい日本語</p>
<p style="font-family: 'Noto Serif JP';font-size:40px;font-weight: 900">美しい日本語</p>
