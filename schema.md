# game

| name | type | example | note |
| --- | --- | --- | --- |
| id | string | 20211128 | 年月日 |
| kind | string | 明治安田生命J2リーグ | リーグ以外なら「ルヴァンカップ」「天皇杯」など |
| section | string | 第41節 | カップ戦なら「２回戦」「準決勝」など |
| partner | string | upr | 無い場合は空文字 |
| thanksday | string | 山陽小野田市 | 無い場合は空文字 |
| startAt | string(Date) | 2021-11-28T14:00:00+09 |  |
| finishAt | string(Date) | 2021-11-28T16:00:00+09 |  |
| weekday | string | 日 | 月/火/水/木/金/土/日のいずれか |
| isHoliday | bool | false | 祝日フラグ |
| opponent | string | ヴァンフォーレ甲府 |  |
| availableParkings | Array[string] | ["paid", "ja", "truck"] | 利用可能な駐車場ID、表示順は駐車場のorder（取得する際のクエリ指定） |
| soldOutParkings | Array[string] | ["paid"] | 売り切れた駐車場（有料駐車場のみ） |
| parkingOpenAdjustments | Array[ParkiparkingOpenAdjustment] | [{"parkingId":"ja", "minutes":120}] | 試合毎の駐車場開場時刻調整 |
| attendance | number | 3000 | 入場者数（事後登録） |
| result | string | win | win/draw/lose（事後登録） |
| goalScore | number | 0 | 得点（事後登録） |
| goalAgainst | number | 0 | 失点（事後登録） |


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
| predictParkingStates | Array[Object([parkingState](#parkingState))] |  | 予測駐車場ステータス |
| adoptionParkingStates | Array[Object([parkingState](#parkingState))] |  | 受け入れ駐車場ステータス |
| images | Array[string] | "/img/parking-ja1.jpg" | 画像パス |

# parkingState

| name | type | example | note |
| --- | --- | --- | --- |
| minutes | number | -60 | 試合開始時間前の分 |
| ratio | number | 0.30 | Viewで「％」表記　|

# parkingCount

| name | type | example | note |
| --- | --- | --- | --- |
| id | string | a4mlJfZSRiR9B6T93sf8J1A3xF02 | ランダム20文字（Firestore自動ID） |
| gameId | string | 20221023 | 試合ID |
| parkingId | string | ja | 駐車場ID(paid/ja/truck/riverbed/panasonicのいずれか) |
| count | number | 1 | 1台 |
|　　createdAt | string(Date) | 2022-04-17T11:22:33+09 | 計測時刻 |

# post

| name | type | example | note |
| --- | --- | --- | --- |
| id | string | RywYwWh2QnxRZb0BFbsm | ランダム20文字（Firestore自動ID） |
| nickname | string | レノ太郎 | 任意のニックネーム（１０文字以内） |
| gameId | string | 20211128 | 試合ID |
| parkingId | string | ja | 駐車場ID |
| parkingMinutes | number | -60 | 試合開始時刻との差分の分 |
|　　postedAt | string(Date) | 2022-04-17T11:22:33+09 | 投稿時刻（サーバー側で入れる） |
| userId | string | rjzW0Lx954O5IHpMlWlmA5NtKMy2 | ユーザーID |

# user

| name | type | example | note |
| --- | --- | --- | --- |
| id | string | rjzW0Lx954O5IHpMlWlmA5NtKMy2 | ランダム20文字（Firestore自動ID） |
| nickname | string | renomaru | TwitterのサムネイルURL |
| photoURL | string | https://pbs.twimg.com/profile_images/....png | TwitterのサムネイルURL |
|　　createdAt | string(Date) | 2022-10-01T22:28:00+09 | 初回認証時刻 |
|　　title | string | 涙の数だけ強くなるサポーター | 称号 |
|　　titleDescription | string | 観戦した中でレノファの負け数が多い方 | 称号説明 |
|　　postTimes | number | ５ | 今シーズンの投稿数 |


