# tenkenkun_ghost_point
<p align="center">
<img width="600" height="400" alt="find_a_ghost_point" src="https://github.com/user-attachments/assets/82050877-5178-4471-83ad-d9d652cd3449" />
</p>

これはOpenStreetMap(OSM)のデータから **タグなし孤立ノード(ゴーストポイント)** を検出し、都道府県別レイヤーの GeoPackage(GPKG)にして出力する Google Colab 用スクリプトです。

PLATEAU インポートなどの作業で、データを持たないノードが誤って残ってしまうことがあります。その「点検候補」を QGIS などで確認できる形にまとめます。

## 何を検出するか
<p align="center">
<img width="600" height="400" alt="17" src="https://github.com/user-attachments/assets/5b4b86ba-1203-4652-a746-35b76c9ff7ed" />
</p>

次の条件をすべて満たすノードを検出します。

- タグが無い、または `created_by` / `source` / `attribution` のみ(`IGNORE_KEYS` で変更可)
- どの way にも含まれていない
- どの relation のメンバーにもなっていない

> **注意**: 検出されるのは「点検候補」です。削除してよいノードとは限りません。編集途中のノードや、意図的に残されたノードも含まれることがあります。必ず目視で確認してください。

## 使い方

 [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zunyu-osm/tenkenkun_ghost_point/blob/main/tenkenkun_ghost_point.ipynb)
 
1. 上のボタンを押し開く。
2. 調べたい地方の番号を入力します。

   | 番号 | 地方 | 含まれる都道府県 | Geofabrik |
   |---|---|---|---|
   | 1 | 北海道 | 北海道 | `hokkaido` |
   | 2 | 東北 | 青森・岩手・秋田・宮城・山形・福島 | `tohoku` |
   | 3 | 関東 | 群馬・栃木・茨城・埼玉・千葉・東京・神奈川 | `kanto` |
   | 4 | 中部 | 新潟・富山・石川・福井・山梨・長野・岐阜・静岡・愛知 | `chubu` |
   | 5 | 近畿(関西) | 大阪・京都・兵庫・奈良・滋賀・和歌山・三重 | `kansai` |
   | 6 | 中国 | 鳥取・島根・岡山・広島・山口 | `chugoku` |
   | 7 | 四国 | 徳島・香川・愛媛・高知 | `shikoku` |
   | 8 | 九州・沖縄 | 福岡・佐賀・長崎・熊本・大分・宮崎・鹿児島・沖縄 | `kyushu` |

3. 選んだ地方の PBF を Geofabrik からダウンロードして自動処理します。
4. 完了し調査の結果存在していると `tenkenkun_ghost_point_{地方}.zip` が自動でダウンロードされます。

## 処理の流れ

1. PBF のダウンロード(進捗バー表示、失敗時は 3 回まで再試行)
2. way / relation が参照しているノード ID を収集(ノード本体は読まない)
3. ノードを走査し、タグなし(または無視タグのみ)かつ未参照のものを抽出
4. 地方全体の結果を、県境ポリゴンで都道府県ごとに振り分け
5. 県別レイヤーの GPKG を作成し、zip に圧縮してダウンロード

各ログ行には経過時間と使用メモリが表示されます。

## 設定

スクリプト先頭の値を変更します。

| 変数 | 既定値 | 説明 |
|---|---|---|
| `IGNORE_KEYS` | `{"created_by", "source", "attribution"}` | これらのタグだけが付いているノードも「タグなし」として扱います |
| `NEAREST_FALLBACK_M` | `5000` | 県境ポリゴンの外(海岸線付近など)にある点を、この距離(m)以内の最寄りの県に割り当てます。`0` にすると割り当てず「県外」レイヤーになります |
| `BATCH` | `1_000_000` | ノード判定のバッチ件数 |
| `CHUNK_REFS` | `20_000_000` | way 参照を何件ごとに重複除去するか(メモリ調整用) |
| `PREF_GEOJSON_URL` | dataofjapan/land | 県境データの URL。より精密なものに差し替え可能です |

## 出力

`tenkenkun_ghost_point_{地方}.zip` の中に GPKG が 1 つ入っています。レイヤーは `{県番号}_{県名}` ごとに分かれています(例: `40_福岡県`)。

| 列 | 内容 |
|---|---|
| `osm_id` | ノードの OSM ID |
| `tag_status` | `タグなし` / `無視タグのみ` |
| `ignored_keys` | 無視タグのみの場合、付いているキー |
| `url` | `https://www.openstreetmap.org/node/{osm_id}` |

該当ノードが 1 件もなかった場合は、GPKG も zip も作成されません。(2026年12月3日時点 北海道では生成されないのを確認しています。)

## 制限・注意

- 県境データは粗いため、県境付近の点は隣県に判定されることがあります。
- Colab の無料枠ではメモリに余裕がありません。大きな地方(北海道・関東など)では、メモリ使用量のログを確認してください。
- PBF は Geofabrik が毎日更新しているものを使うため、結果は取得時点のデータに基づきます。
- １地方あたり調査完了するまで20~30分かかる場合があります。
 
## 動作環境

- Google Colab(Python 3)
- 実行時に自動でインストールするもの: `osmium`(pyosmium 4.0 以上)
- 利用するライブラリ: numpy, pandas, geopandas, requests, tqdm

## データの出典・ライセンス

- 地図データ: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors（[ODbL](https://opendatacommons.org/licenses/odbl/)）。配信: [Geofabrik](https://download.geofabrik.de/)
- 都道府県境データ: [dataofjapan/land](https://github.com/dataofjapan/land) の japan.geojson を使用しています。元データは国土地理院「地球地図日本」に由来します。
- このノートブックのコード: MIT License

出力されるGPKGにはOSMのデータが含まれるため、利用・再配布するときはODbLの条件（出典の表示など）に従ってください。

## 最後に
このプロジェクトは、AIツールの支援を受けて開発されました。
