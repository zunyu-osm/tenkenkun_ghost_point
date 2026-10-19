# tenkenkun_ghost-point
これは、 OpenStreetMap の データからゴーストのようにただそこに存在している特に値を持たないPointノードを見つける Google Colab ノートブック です。
<br>
PLATEAUの建物データをインポートしたあとに、建物の頂点の上へ誤って追加されてしまった不要なポイントを見つける用途を想定しています。

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zunyu-osm/tenkenkun_point/blob/main/tenkenkun_point.ipynb)

## 何が検出できるか

デジタルゆえか編集者も気づかないうちに建物の頂点上に多くのポイントノードが追加されていることに気づきました。

<p align="center">
  <img width="547" height="435" alt="Image" src="https://github.com/user-attachments/assets/92dda74f-d238-4b19-87aa-34253c885cb5" /><br>
  © OpenStreetMap contributors
</p>

今回はこれを検出します。footwayと違って数は少ないと思うので地方を選択してもらいます。
<br>
次の条件を満たすノード(点)を検出します。

- タグになにか機能する値(amenityやleisureなど)が1つもない（`created_by` / `source` / `attribution` だけが付いたものも「タグなし」として扱います）
- どのwayにも、どのrelationにも属していない

検出したものは、位置によって2つのレイヤに分けて出力します。

| レイヤ | 内容 |
|---|---|
| `{地方名}_P1_建物頂点上のタグなしポイント` | 建物(`building` / `building:part`)の頂点と同じ位置にあるもの。誤追加の可能性が高いので、先にこちらを確認してください |
| `{地方名}_P2_タグなし孤立ポイント_その他` | 建物とは無関係な場所にある、タグなしの孤立ノード |

各レイヤには次の列が入ります。

| 列 | 内容 |
|---|---|
| `osm_id` | ノードのID |
| `tag_status` | 「タグなし」または「無視タグのみ」 |
| `ignored_keys` | 無視タグのみの場合、付いているキー |
| `building_ways` | （P1のみ）重なっている建物wayのID。最大5件 |
| `url` | OSMのノードページ |

## 使い方

1. 上の「Open In Colab」から、このノートブックをColabで開きます。
2. セルを実行すると、地方の一覧が表示されます。**番号を1つだけ**入力します（1〜7）。
3. 処理が終わると、結果の入ったZIPファイルが自動でダウンロードされます。中身は `{地方名}のタグなしポイント.gpkg` です。
4. GPKGファイルは、QGISなどで開いて確認できます。

処理の流れは次のとおりです。

1. Geofabrikから、その地方のPBFファイルを取得します。
2. PBFファイルを読み、孤立したタグなしノードと建物の頂点を集めます。
4. 孤立ノードのうち、建物の頂点と同じ位置にあるものを判定します。

## 設定

セルの冒頭にある値を変えると、挙動を調整できます。

| 設定 | 既定値 | 意味 |
|---|---|---|
| `IGNORE_KEYS` | `created_by` / `source` / `attribution` | これだけが付いたノードを「タグなし」とみなす。完全なタグなしだけにしたい場合は空にする |
| `TOL_M` | `0.0` | 建物の頂点との一致を許す距離（m）。0なら約1mm。数cmのずれも拾うなら `0.03` など |
| `MAX_BLDG_WAYS` | `5` | 重なっている建物wayのIDを、1ポイントあたり何件まで出すか |

## 注意

- 地方なので、PBFファイルの読み込みに数分かかり、メモリも1〜2GBほど使います。
- 県境には簡易なポリゴンを使っているため、県境付近では、隣の県のデータが約1km分まで混ざることがあります。
- 検出されたポイントは**候補**です。削除する前に、OSM上で履歴や周辺の状況を確認してください。

## データの出典・ライセンス

- **地図データ:** © OpenStreetMap contributors（[ODbL](https://www.openstreetmap.org/copyright)）。データ配信: [Geofabrik](https://download.geofabrik.de/)
- **都道府県境データ:** [dataofjapan/land](https://github.com/dataofjapan/land) のデータを使用しています。（元データ: 地球地図日本）
- **このノートブックのコード:** MIT License

出力されるGPKGにはOSMのデータが含まれるため、利用・再配布するときはODbLの条件（出典の表示など）に従ってください。
