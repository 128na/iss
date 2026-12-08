# ai_layers

`src/ai/` の `.ai` 40 個を Illustrator で書き出した物。隠しレイヤーの中身も読めるようにするための保険。`<名前>/` ごとに次が入る。

| ファイル | 中身 |
|---|---|
| `tree.json` | レイヤーの木（サブレイヤーまで）。各ノードの `path`（`0-3` = 最上位の 0 番の下の 3 番）・`name`・`visible`・個数・範囲。`totals` は書類全体の数 |
| `all.png` | 全レイヤーを表示にした絵 |
| `layer_<path>.png` / `.pdf` | そのレイヤー自身の物だけの絵（サブレイヤーは隠す） |
| `<名前>_layers.pdf` | 全レイヤーを Acrobat レイヤー（PDF の OCG）にした PDF（全アートボード） |

- 書き出し: 2026-12-08（`<名前>_layers.pdf`）。Illustrator 2027（COM の `Application.Version` = 31.0.0）。`tree.json` と `layer_*` は 2026-12-02 から。
- 書き出しの道具と手順は、アドオン開発側のリポジトリ（`128na/simutrans-addon-dev`）の `docs/reference/iss-ai-source.md` と `tools/illustrator/`。`.ai` は保存していない。

## 層付き PDF（`<名前>_layers.pdf`）の作り

- `PDFSaveOptions`: `acrobatLayers = true`、`compatibility = ACROBAT7`、`preserveEditability = false`。全アートボードを書く（`road_under` は 2 ページ）。
- `acrobatLayers = true` だけでは足りない。確かめた結果（`util_round_about` で試した）:
  - 隠しレイヤーは PDF に書かれない（OCG にもならない）。
  - OCG になるのは最上位のレイヤーだけで、サブレイヤーは親に含まれる。
- そこで次の手順にした（保存しない一時的な変更。元の `.ai` は無傷）:
  1. 全レイヤー（サブレイヤーまで）の「祖先も含めた実効の表示」を記録する。
  2. 全部ロック解除・表示にする。
  3. レイヤー名を `<path> <親>/<子>`（例 `0-3 配置作成用/塗り`）にし、サブレイヤーを最上位へ移す。`<path>` は `tree.json` の `path` と同じ。
  4. 書き出す。
  5. PyMuPDF で、記録した実効の表示を OCG の初期の on/off に反映して増分保存する（`layer_ui_configs` の `on`）。元の表示と同じ状態で開く。
- 副作用: サブレイヤーを最上位へ移すので、PDF の中の重なり順は元の `.ai` と違う。重なりを正確に見るときは `all.png` か `layer_*` を使う。

## 読み方の例

PyMuPDF（`pip install pymupdf`）で。

```python
import pymupdf
d = pymupdf.open("util_round_about/util_round_about_layers.pdf")
for u in d.layer_ui_configs():          # 名前・初期の on/off
    print(u["text"], u["on"])
for u in d.layer_ui_configs():          # 全部表示にして描く
    d.set_layer_ui_config(u["number"], 0)   # 0 = on, 2 = off
d[0].get_pixmap(alpha=True).save("all.png")
```

## 確かめ（2026-12-08）

- 40 個すべて: OCG の数 = `tree.json` のレイヤーの数、名前の `<path>` が全部 `tree.json` と合う。初期に off の OCG の数 = 元の実効で隠れているレイヤーの数。
- パスの数（PyMuPDF の `get_drawings()` を全 OCG on で数えた値）は `tree.json` の `totals.pathItems` と一致しない。1 本が複数の描画になる物（複合パス・グラデーション・クリップなど）や、Illustrator が数えない物があるためと思われる（理由は未確認）。`util_round_about` は 2785（Illustrator 2547）。大きく違う物は `util_embankment`（133693 / 303）、`water`（107942 / 320）、`water_canal`（37201 / 1338）、`icon_util2`（30792 / 1324）。
