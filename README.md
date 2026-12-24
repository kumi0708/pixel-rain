**日本語** | [English](./README.en.md)

# ドット絵の雨

とにかくアセットをたくさん見たかった。

4,000種類×5画風、あわせて20,000点のドット絵が、ランダムに空から降ってくるページです。

**▶ [ブラウザで見る](https://kumi0708.github.io/pixel-rain/)**

[![ドット絵が次々に降ってくる画面](./assets/preview.png)](https://kumi0708.github.io/pixel-rain/)

## 遊び方

- 眺める：絵柄は約2秒ごとに入れ替わります。地面に落ちると、絵柄のまま崩れます。
- カーソルを近づける：風が吹いて、ドット絵が避けていきます。素早く振ると突風になります。
- 画面下のボタン：降る量と画風を選べます。スペースキーで止められます。

## 手元で動かす

ビルドもサーバーも不要です。リポジトリをダウンロードして、`index.html` をブラウザで開いてください。

動きは `index.html` の中の値で変えられます。

| 値 | 変わるもの |
| --- | --- |
| `POWER` | 降る数と速さ |
| `PIECES_ACROSS` | 崩れる細かさ |
| `GRAVITY` | 破片が落ちる速さ |
| `WIND_RADIUS` | 風が届く距離 |
| `WIND_FORCE` | 風の強さ |

## ドット絵について

ドット絵はすべて、goemon-labs さんの [Pixel Grove](https://github.com/goemon-labs/pixel-grove) のものです。画像ファイルではなく、JavaScriptのコードで描かれています。1点ずつ探したいときは [Pixel Grove の図鑑](https://goemon-labs.github.io/pixel-grove/) をどうぞ。

## ライセンス

[CC0 1.0](./LICENSE)。Pixel Grove と同じく、自由に使えます。
