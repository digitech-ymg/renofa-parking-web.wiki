# game

| name | type | example | note |
| --- | --- | --- | --- |
| kind | string | 明治安田生命J2リーグ | リーグ以外なら「ルヴァンカップ」「天皇杯」など |
| section | string | 第41節 | カップ戦なら「２回戦」「準決勝」など |
| partner | string | upr | アウェイや無い場合は空文字 |
| thanksday | string | 山陽小野田市 | 無い場合は空文字 |
| startAt | string(Date) | 2021-11-28T14:00:00+09 |  |
| finishAt | string(Date) | 2021-11-28T16:00:00+09 |  |
| opponent | string | ヴァンフォーレ甲府 |  |
| availableParkings | Array[string] | ["paid", "ja", "truck"] | 利用可能な駐車場ID、表示順は駐車場のorder（取得する際のクエリ指定） |

# parking

| name | type | example | note |
| --- | --- | --- | --- |
| id | string | ja | 駐車場ページとかで使う識別キー（略称英字） |
| order | number | 1 | 一覧ページの表示順 |
| name | string | JA山口 |  |
| officialName | string | JA山口県 山口統括本部支社臨時駐車場 |  |
| address | string | 山口市維新公園３丁目１１−１ |  |
| carCapacity | number | 100 | 収容台数 |
| distanceToStadium | number | 90 | 単位はメートル |
| timeToStadium | number | 2 | 単位は分 |
| latitude | number | 34.1548353 | for googleMap |
| longitude | number | 131.4409601 | for googleMap |
| routeUrl | string | https://.... | for googleMap embed url |
| hourToOpen | number | 3 | 試合開始時間前に開場する時間 |
| hourToClose | number | 2 | 試合終了時間後に閉場する時間 |
| predicts | Array[Object([predict](#predict))] |  |  |
| images | Array[string] | "/img/parking-ja1.jpg" | 画像パス |

## predict

| name | type | example | note |
| --- | --- | --- | --- |
| minutes | number | -60 | 試合開始時間前の分 |
| ratio | number | 0.30 | Viewで「％」表記　|
