# IKEA SKÅDIS 用 キムワイプホルダー（SKADIS Kimwipes Holder）

IKEA の有孔ボード **SKÅDIS（スコーディス）** に **キムワイプ S-200** を取り付けるための、左右2パーツ構成のホルダーです。

![実物写真（IKEA SKÅDIS 取り付け状態）](./photo.jpg)

## 特徴
- **サポートなしで印刷可能**: フックの爪を外側の面にそろえた形状にしており、広い外側の面を下にしてそのまま印刷できます。
- **フック一体型**: 背面とフックが一体になっており、ボードの穴から爪が出て下向きに掛かる構造です。
- **嵌め合いテスト用パーツ付き**: 本体を印刷する前に、お手元の SKÅDIS ボードやフィラメント収縮との相性を `hook fit test.stl` で確認できます。

![プレビュー（取り付け状態・印刷の向き）](./preview%20wide%20face%20down.png)

![プレビュー（背面・断面図）](./preview%20back%20view.png)

## 同梱ファイル

| ファイル | 内容 |
|---|---|
| [`SKADIS Kimwipes holder wide face down.3mf`](./SKADIS%20Kimwipes%20holder%20wide%20face%20down.3mf) | 印刷用 3MF |
| [`SKADIS Kimwipes holder wide face down.step`](./SKADIS%20Kimwipes%20holder%20wide%20face%20down.step) | 編集・調整用 STEP |
| [`left.stl`](./left.stl) | 左側パーツ（STL） |
| [`right.stl`](./right.stl) | 右側パーツ（STL） |
| [`hook fit test.stl`](./hook%20fit%20test.stl) | フック嵌め合い確認用テストパーツ（STL） |

## 印刷メモ
- **対応サイズ**: キムワイプ S-200
- **印刷の向き**: 広い外側の面が下（ベッド面）
- **サポート**: なし
- まず `hook fit test.stl` を印刷してボードの穴に無理なく掛かるか確認してから、`left.stl` / `right.stl`（または `.3mf`）を印刷するのがおすすめです。
