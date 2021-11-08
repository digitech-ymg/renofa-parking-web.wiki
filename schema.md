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
| name | string | JA山口 |  |
| address | string | 山口市維新公園３丁目１１−１ |  |
| latitude | number | 34.1548353 | for googleMap |
| longitude | number | 131.4409601 | for googleMap |
| openAt | string(Date) | 2021-11-28T11:00:00+09 | 開場時刻 |
| closeAt | string(Date) | 2021-11-28T16:00:00+09 | 閉場時刻 |
| status | string | enable | "disable"\|"enable"\|"full"、満車時に"full"にして予測よりこちらを優先する |
| predicts | Array[Object([predict](#predict))] |  |  |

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
      "name": "JA山口",
      "address": "山口市維新公園３丁目１１−１",
      "latitude": 34.1548353,
      "longitude": 131.4409601,
      "openAt": "2021-11-28T11:00:00+09",
      "closeAt": "2021-11-28T16:00:00+09",
      "status": "enable",
      "predicts": [
        { "at": "2021-11-28T11:00:00+09", "ratio": 0.0 },
        { "at": "2021-11-28T11:30:00+09", "ratio": 0.5 },
        { "at": "2021-11-28T12:00:00+09", "ratio": 0.85 },
        { "at": "2021-11-28T12:30:00+09", "ratio": 1.0 },
        { "at": "2021-11-28T13:00:00+09", "ratio": 1.0 },
        { "at": "2021-11-28T13:30:00+09", "ratio": 1.0 },
        { "at": "2021-11-28T14:00:00+09", "ratio": 1.0 },
        { "at": "2021-11-28T14:30:00+09", "ratio": 1.0 },
        { "at": "2021-11-28T15:00:00+09", "ratio": 1.0 },
        { "at": "2021-11-28T15:30:00+09", "ratio": 1.0 },
        { "at": "2021-11-28T16:00:00+09", "ratio": 1.0 }
      ]
    },
  ],
  "opponent": "ヴァンフォーレ甲府"
}
```
