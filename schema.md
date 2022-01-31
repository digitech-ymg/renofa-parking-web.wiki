# game

| name | type | example | note |
| --- | --- | --- | --- |
| kind | string | 明治安田生命J2リーグ | リーグ以外なら「ルヴァンカップ」「天皇杯」など |
| section | string | 第41節 | カップ戦なら「２回戦」「準決勝」など |
| partner | string | upr | アウェイや無い場合は空文字 |
| thanksday | string | 山陽小野田市 | 無い場合は空文字 |
| startAt | string(Date) | 2021-11-28T14:00:00+09 |  |
| finishAt | string(Date) | 2021-11-28T16:00:00+09 |  |
| parkings | Array[Object([parking](#parking))] |  |  |
| opponent | string | ヴァンフォーレ甲府 |  |

# parking

| name | type | example | note |
| --- | --- | --- | --- |
| key | string | ja | 駐車場ページとかで使う識別キー（略称英字） |
| name | string | JA山口 |  |
| officialName | string | JA山口県 山口統括本部支社臨時駐車場 |  |
| address | string | 山口市維新公園３丁目１１−１ |  |
| carCapacity | number | 100 | 収容台数 |
| distanceToStadium | number | 90 | 単位はメートル |
| timeToStadium | number | 2 | 単位は分 |
| latitude | number | 34.1548353 | for googleMap |
| longitude | number | 131.4409601 | for googleMap |
| routeUrl | string | https://.... | for googleMap embed url |
| openAt | string(Date) | 2021-11-28T11:00:00+09 | 開場時刻 |
| closeAt | string(Date) | 2021-11-28T16:00:00+09 | 閉場時刻 |
| status | string | enable | "disable"\|"enable"\|"full"、満車時に"full"にして予測よりこちらを優先する |
| predicts | Array[Object([predict](#predict))] |  |  |
| images | Array[string] | "/img/parking-ja1.jpg" | 画像パス |

## predict

| name | type | example | note |
| --- | --- | --- | --- |
| at | string(Date) | 2021-11-28T11:15:00+09 | 時刻 |
| ratio | number | 0.30 | Viewで「％」表記　|

# sample-20211128

2021年11月28日で使うやつ。
```json
{
  "kind": "明治安田生命J2リーグ",
  "section": "第41節",
  "partner": "upr",
  "thanksday": "山陽小野田市",
  "startAt": "2021-11-28T14:00:00+09",
  "finishAt": "2021-11-28T16:00:00+09",
  "parkings": [
    {
      "key": "paid",
      "name": "有料駐車場",
      "officialName": "有料駐車場",
      "address": "山口市維新公園４-７",
      "carCapacity": 300,
      "distanceToStadium": 90,
      "timeToStadium": 2,
      "latitude": 34.152718,
      "longitude": 131.436113,
      "routeUrl": "https://...",
      "openAt": "2021-11-28T08:00:00+09",
      "closeAt": "2021-11-28T18:00:00+09",
      "status": "enable",
      "predicts": [
        { "at": "2021-11-28T08:00:00+09", "ratio": 0.00 },
        { "at": "2021-11-28T08:30:00+09", "ratio": 0.01 },
        { "at": "2021-11-28T09:00:00+09", "ratio": 0.02 },
        { "at": "2021-11-28T09:30:00+09", "ratio": 0.03 },
        { "at": "2021-11-28T10:00:00+09", "ratio": 0.04 },
        { "at": "2021-11-28T10:30:00+09", "ratio": 0.05 },
        { "at": "2021-11-28T11:00:00+09", "ratio": 0.07 },
        { "at": "2021-11-28T11:30:00+09", "ratio": 0.08 },
        { "at": "2021-11-28T12:00:00+09", "ratio": 0.1 },
        { "at": "2021-11-28T12:30:00+09", "ratio": 0.14 },
        { "at": "2021-11-28T13:00:00+09", "ratio": 0.19 },
        { "at": "2021-11-28T13:30:00+09", "ratio": 0.35 },
        { "at": "2021-11-28T14:00:00+09", "ratio": 0.5 }
      ],
      "images": [
        "/img/parking-paid1.jpg",
        "/img/parking-paid2.jpg"
      ]
    },
    {
      "key": "ja",
      "name": "JA山口",
      "officialName": "JA山口県 山口統括本部支社臨時駐車場",
      "address": "山口市維新公園３丁目１１−１",
      "carCapacity": 100,
      "distanceToStadium": 90,
      "timeToStadium": 2,
      "latitude": 34.1548353,
      "longitude": 131.4409601,
      "routeUrl": "https://...",
      "openAt": "2021-11-28T11:00:00+09",
      "closeAt": "2021-11-28T18:00:00+09",
      "status": "disable",
      "predicts": [
        { "at": "2021-11-28T11:00:00+09", "ratio": 0.00 },
      ],
      "images": [
        "/img/parking-ja1.jpg",
        "/img/parking-ja2.jpg"
      ]
    },
    {
      "key": "truck",
      "name": "トラック協会",
      "officialName": "山口県トラック協会臨時駐車場",
      "address": "山口市宝町２−８４",
      "carCapacity": 100,
      "distanceToStadium": 1300,
      "timeToStadium": 16,
      "latitude": 34.158161,
      "longitude": 131.4450973,
      "routeUrl": "https://...",
      "openAt": "2021-11-28T08:00:00+09",
      "closeAt": "2021-11-28T18:00:00+09",
      "status": "enable",
      "predicts": [
        { "at": "2021-11-28T08:00:00+09", "ratio": 0.0 },
        { "at": "2021-11-28T08:30:00+09", "ratio": 0.01 },
        { "at": "2021-11-28T09:00:00+09", "ratio": 0.02 },
        { "at": "2021-11-28T09:30:00+09", "ratio": 0.03 },
        { "at": "2021-11-28T10:00:00+09", "ratio": 0.05 },
        { "at": "2021-11-28T10:30:00+09", "ratio": 0.1 },
        { "at": "2021-11-28T11:00:00+09", "ratio": 0.16 },
        { "at": "2021-11-28T11:30:00+09", "ratio": 0.44 },
        { "at": "2021-11-28T12:00:00+09", "ratio": 0.78 },
        { "at": "2021-11-28T12:30:00+09", "ratio": 0.93 },
        { "at": "2021-11-28T13:00:00+09", "ratio": 1.0 }
      ],
      "images": [
        "/img/parking-truck1.jpg",
        "/img/parking-truck2.jpg"
      ]
    },
    {
      "key": "riverbed",
      "name": "河川敷",
      "officialName": "椹野川河川敷臨時駐車場",
      "address": "山口市黒川",
      "carCapacity": 200,
      "distanceToStadium": 2000,
      "timeToStadium": 25,
      "latitude": 34.1618553,
      "longitude": 131.4392773,
      "routeUrl": "https://...",
      "openAt": "2021-11-28T08:00:00+09",
      "closeAt": "2021-11-28T18:00:00+09",
      "status": "enable",
      "predicts": [
        { "at": "2021-11-28T08:00:00+09", "ratio": 0.0 },
        { "at": "2021-11-28T08:30:00+09", "ratio": 0.0 },
        { "at": "2021-11-28T09:00:00+09", "ratio": 0.0 },
        { "at": "2021-11-28T09:30:00+09", "ratio": 0.0 },
        { "at": "2021-11-28T10:00:00+09", "ratio": 0.0 },
        { "at": "2021-11-28T10:30:00+09", "ratio": 0.0 },
        { "at": "2021-11-28T11:00:00+09", "ratio": 0.0 },
        { "at": "2021-11-28T11:30:00+09", "ratio": 0.0 },
        { "at": "2021-11-28T12:00:00+09", "ratio": 0.02 },
        { "at": "2021-11-28T12:30:00+09", "ratio": 0.06 },
        { "at": "2021-11-28T13:00:00+09", "ratio": 0.18 },
        { "at": "2021-11-28T13:30:00+09", "ratio": 0.4 },
        { "at": "2021-11-28T14:00:00+09", "ratio": 0.7 }
      ],
      "images": [
        "/img/parking-riverbed1.jpg",
        "/img/parking-riverbed2.jpg"
      ]
    },
    {
      "key": "panasonic",
      "name": "パナソニック",
      "officialName": "パナソニックエレクトロニックデバイス山口臨時駐車場",
      "address": "山口市朝田作田口1285",
      "carCapacity": 400,
      "distanceToStadium": 1700,
      "timeToStadium": 20,
      "latitude": 34.1476964,
      "longitude": 131.4270984,
      "routeUrl": "https://...",
      "openAt": "2021-11-28T10:00:00+09",
      "closeAt": "2021-11-28T18:00:00+09",
      "status": "disable",
      "predicts": [
        { "at": "2021-11-28T10:00:00+09", "ratio": 0.0 }
      ],
      "images": [
        "/img/parking-panasonic1.jpg",
        "/img/parking-panasonic2.jpg"
      ]
    }
  ],
  "opponent": "ヴァンフォーレ甲府"
}
```
