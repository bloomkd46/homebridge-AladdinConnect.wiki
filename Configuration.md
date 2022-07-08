# Settings

| Entry                   | Type    | Default         | Required | Explanation                                                                                                                                                           |
| ----------------------- | ------- | --------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Name                    | String  | Aladdin Connect | true     | What Name To Display In The Logs                                                                                                                                      |
| Email                   | String  | N/A             | true     | Email address used for your Aladdin Connect account.                                                                                                                  |
| Password                | String  | N/A             | true     | Password used for your Aladdin Connect account                                                                                                                        |
| Include Battery Status  | Boolean | true            | false    | Whether Or Not To Include Garage Door Battery Status (If Supported By Device)                                                                                         |
| Low Battery Level       | Integer | 15              | false    | Low battery level percent. Default 15                                                                                                                                 |
| Refresh Interval        | Integer | 12              | false    | Normal status refresh interval, in seconds. Default: 12                                                                                                               |
| Active Refresh Interval | Integer | 3               | false    | Refresh interval in seconds to use once device state changes are detected. Default: 3                                                                                 |
| Active Refresh Duration | Integer | 300             | false    | Duration in seconds to use the Active Refresh Interval to query for additional device state changes. Default: 300                                                     |
| Log Level               | Number  | 3               | false    | How Much To Display In The Homebridge Log: `0: None, 1: Door Stopped/Obstruction Detected, 2: Open/Close Events, 3: Opening/Closing Events, 4: Battery Level Updates` |
