# COROS MCP 工具说明

[返回首页](../../README.zh.md) | [接入指南](getting-started.md) | [English](../en/tools.md)

本文介绍 COROS MCP 各工具的用途、主要参数、返回内容和使用限制。

[运动记录与分析](#activities) | [身体状态与恢复](#health) | [训练计划与课程](#training) | [路线与地图标记](#routes) | [个人资料与设备](#profile) | [意见反馈](#feedback)

<a id="activities"></a>

## 运动记录与分析

<a id="querysportrecords"></a>

### 查询运动记录 · `querySportRecords`

按日期、运动类型、距离、时长、平均配速和地点筛选运动记录，为详情分析、分段查询和 FIT 下载定位活动。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `startDate` | string | 可选 | 开始日期，格式 yyyyMMdd；省略时取结束日期前 6 天。 |
| `endDate` | string | 可选 | 结束日期，格式 yyyyMMdd；省略时取今天，按 COROS 账号时区计算。 |
| `sportTypeCodes` | integer[] | 可选 | 运动记录类型编码列表；省略时不限制运动类型。 |
| `minDistanceKm` | number | 可选 | 最小距离，单位 km。 |
| `maxDistanceKm` | number | 可选 | 最大距离，单位 km。 |
| `minDurationMinutes` | integer | 可选 | 最小时长，单位分钟。 |
| `maxDurationMinutes` | integer | 可选 | 最大时长，单位分钟。 |
| `maxAveragePace` | string | 可选 | 最大平均配速，如 `5:30` 表示 5 分 30 秒/km。 |
| `locationKeyword` | string | 可选 | 地点关键字。 |
| `limit` | integer | 可选 | 最多返回条数；默认 20。 |

**返回内容：** 符合条件的运动记录，包括日期、运动类型、地点、距离、时长、配速或速度，以及供后续详情查询使用的活动标识（`labelId`）、运动类型编码（`sportType`）和起止时间戳（`startTimestamp`、`endTimestamp`）。

**返回示例**

```text
Sport Records — 2026-09-19 to 2026-10-18 (1 records)

1. Sport(9807) — 2026-10-03
   Duration: 2:12:38 | Distance: 12.03 km
   Average Pace: 11:01 /km
```

**限制与提示**

- 默认范围为最近 7 天。需要更早的记录时，应明确指定日期。
- `limit` 控制本次返回条数；返回条数不等于历史记录总数。运动类型须使用数字编码，不能直接传运动名称。

<a id="查询单次运动详情--getactivitydetail"></a>
<a id="getactivitydetail"></a>
<a id="queryactivitysummary"></a>

### 查询运动概要 · `queryActivitySummary`

查看一次运动的整体表现。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `labelId` | string | 必填 | 活动标识，取自 `querySportRecords` 的查询结果。 |
| `sportType` | integer | 必填 | 同一条运动记录的运动类型编码。 |

**返回内容：** 运动时长、距离、心率、配速或速度、海拔和步频等汇总指标。可用指标因运动类型和设备而异。

**返回示例**

```text
Sport(9807) Activity Details

Workout Time: 2:12:38
Distance: 12.03 km
Average Pace: 11:01 /km
Average Heart Rate: 76 bpm
Calories: 372 kcal
```

**限制与提示**

- 运动尚未结束时，已上传的指标仍可能变化。

<a id="queryactivitydetail"></a>

### 查询运动详情 · `queryActivityDetail`

了解运动时的环境、所用装备及运动后的心率变化。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `labelId` | string | 必填 | 活动标识，取自 `querySportRecords` 的查询结果。 |
| `sportType` | integer | 必填 | 同一条运动记录的运动类型编码。 |

**返回内容：** 记录设备、配件、关联装备、天气、逐秒恢复心率和攀岩线路等信息，具体取决于实际记录。组合运动按子项目分别展示。

**限制与提示**

- 运动尚未结束时，结果会标注“进行中”，仅包含已上传的数据。
- 查看整场运动的平均心率、配速等指标，请使用 [`queryActivitySummary`](#queryactivitysummary)。

<a id="查询默认分圈或分段--queryactivitylapdata"></a>
<a id="queryactivitylapdata"></a>

### 查询分圈与 CP 点分段 · `queryActivityLapData`

查看运动中记录的分圈，或仅查看检查点（CP）分段。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `labelId` | string | 必填 | 活动标识，取自 `querySportRecords` 的查询结果。 |
| `sportType` | integer | 必填 | 同一条运动记录的运动类型编码。 |
| `lapKind` | string | 可选 | 默认 `all` 返回所有分圈。`cp` 仅返回 CP 点分段。 |

**返回内容：**

- `all` 返回 JSON，包含指标说明、分圈数据及可用的全程汇总。每圈可包含圈号、距离、用时、配速或速度、平均和最大心率、步频、步幅、功率、爬升和下降等。
- `cp` 返回文本，按 CP1、CP2 等顺序列出分段，保留原始圈号、已记录的检查点名称和可用指标。

**返回示例**

```json
{
  "lapGroups": [
    {
      "laps": [
        {
          "lapIndex": 1,
          "distance": 100000,
          "time": 360.41,
          "totalLength": 360.41,
          "avgPace": 360.41,
          "avgSpeedV2": 998.86,
          "vertSpeed": 29.96,
          "avgPower": 236,
          "avgHr": 143,
          "maxHr": 152,
          "groundTime": 269,
          "groundBalance": 0.0,
          "avgCadence": 155,
          "maxCadence": 162,
          "strideRatio": 90,
          "strideHeight": 98,
          "avgStrideLength": 107,
          "formPower": 0,
          "legStiffness": 0,
          "elevGain": 7.0,
          "totalDescent": 4.0,
          "bodyTemperature": 0,
          "adjustedPace": 355
        }
      ]
    }
  ]
}
```

**限制与提示**

- 示例中的 `distance` 为 100,000 厘米（1 公里）。`time` 是单圈用时，`totalLength` 是累计用时，单位均为秒。第一圈的两项数值相同。
- 分圈以设备记录为准，每圈不一定是 1 公里。汇总时应避免重复计算重叠分组或全程合计。
- 运动进行中时，`all` 的结果会包含 `activityStatus`。
- 查询最后 5 分钟等自定义时间段，请使用 [`queryCustomActivityLapData`](#querycustomactivitylapdata)。

<a id="querycustomactivitylapdata"></a>

### 查询自定义时间段 · `queryCustomActivityLapData`

查询一次活动内指定时间窗口的分段数据，例如最后 5 分钟。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `labelId` | string | 必填 | 活动标识，由运动记录查询结果取得。 |
| `sportType` | integer | 必填 | 该活动对应的运动类型编码，使用查询结果中的值。 |
| `startTimestamp` | integer | 必填 | 所选时间段开始的 Unix 时间戳，单位秒。 |
| `endTimestamp` | integer | 必填 | 所选时间段结束的 Unix 时间戳，单位秒。 |

**返回内容：** 所选时间段内可用的运动数据。

**限制与提示**

- 时间戳单位为秒，不能使用毫秒；结束时间须晚于开始时间，且所选时段必须位于该次运动的起止范围内。

<a id="queryactivitymarkers"></a>

### 查询运动标记点 · `queryActivityMarkers`

查看某次运动过程中记录的标记点，包括沿途拍摄的照片、视频、文字笔记及语音转写后保存的笔记。可用于运动回顾、旅行记录整理及轨迹可视化等场景。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `labelId` | string | 必填 | 活动标识，取自 `querySportRecords` 的查询结果。 |

**返回内容**

| 信息类别 | 具体内容 |
|---|---|
| 基础信息 | 标记时间、名称、类型及所属运动分段 |
| 地理位置 | 经纬度、海拔、城市及详细地址 |
| 文字笔记 | 用户手动输入的文字笔记及语音转写后保存的笔记 |
| 多媒体信息 | 标记点关联的照片、视频下载链接，支持多个附件 |
| 水情信息 | 水深、水色、水温、采样数量及抛投距离等 |
| 鱼获信息 | 鱼种、鱼体长度及重量等 |

**限制与提示**

- 标记时间按 COROS 账号时区显示。
- 各项信息根据实际记录情况返回。
- 照片和视频的临时签名下载链接有效期为 48 小时，过期后可重新查询获取。
- 暂不支持获取原始录音文件。
- 查询地图上保存的全部标记点，请使用 [`queryMapMarkers`](#querymapmarkers)。

<a id="querypersonalrecords"></a>

### 查询个人纪录 · `queryPersonalRecords`

查看跑步或骑行的个人最佳成绩。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `sport` | string | 必填 | `run` 表示跑步，`cycle` 表示骑行。 |

**返回内容：** 各距离的最佳用时、最长距离、最大爬升以及相应的日期和可用的活动标识。骑行还可返回不同持续时间的功率纪录。

<a id="uploadactivityfile"></a>

### 导入运动记录 · `uploadActivityFile`

导入单个 FIT 文件或包含多个 FIT 文件的 ZIP 压缩包，也可查询导入进度。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `fileUrl` | string | 条件必填 | 可公开访问的 HTTPS 文件链接，文件最大 100 MB。与 `fileContentBase64` 二选一。 |
| `fileContentBase64` | string | 条件必填 | 文件的完整 Base64 编码，解码后最大 1 MB。与 `fileUrl` 二选一。 |
| `fileName` | string | 可选 | 含 `.fit` 或 `.zip` 扩展名的文件名。省略时根据链接或文件内容确定。 |
| `importId` | string | 条件必填 | 查询进度时仅传此项，值取自导入结果。 |

**返回内容：** 文件受理后返回 `importId` 和处理状态。查询进度时，还可查看文件总数、已处理数、成功数、失败数和预计剩余时间。

**限制与提示**

- 文件在后台导入，请等待上一次导入完成后再上传。如达到上传次数上限，请按返回的提示稍后重试。
- 通过链接导入时，文件下载限时 60 秒，最多允许 3 次重定向。
- ZIP 内仅支持 FIT 文件，最多 2,000 个，解压后总大小上限为 2 GB。
- 重新导入已有或已删除的运动会恢复原记录，不会生成重复记录。

<a id="downloadactivityfitfiles"></a>

### 下载 FIT 文件 · `downloadActivityFitFiles`

下载一条或多条运动记录的 FIT 文件，供支持文件接收和解析的客户端进一步分析。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `labelId` | string | 条件必填 | 按单次活动下载时提供；与 sportType 一起使用。 |
| `sportType` | integer | 条件必填 | 提供 labelId 时必填；按日期查询时可作为运动类型筛选。 |
| `startDate` | string | 可选 | 按日期查询时使用，格式 yyyyMMdd；省略时取 COROS 账号时区的今天。 |
| `endDate` | string | 可选 | 结束日期 yyyyMMdd；省略时与 startDate 相同。 |
| `limit` | integer | 可选 | 单次最多返回文件数，默认 5，最大 10。 |

**返回内容：** 一个或多个 FIT 运动文件。

**限制与提示**

- 请在运动结束并同步后，按用户明确要求或经用户同意导出 FIT 文件。
- 文件和下载链接共用额度，每位平台用户在 24 小时内最多获取 50 个文件。
- 可用数据和采样间隔取决于实际记录。
- 如果 AI 客户端无法接收文件，可改用 [`queryActivityFitFileDownloadUrls`](#queryactivityfitfiledownloadurls) 获取下载链接。

<a id="queryactivityfitfiledownloadurls"></a>

### 获取 FIT 下载链接 · `queryActivityFitFileDownloadUrls`

在客户端不能直接接收 FIT 文件时，获取原始文件下载链接。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `labelId` | string | 条件必填 | 按单次活动下载时提供；与 sportType 一起使用。 |
| `sportType` | integer | 条件必填 | 提供 labelId 时必填；按日期查询时可作为运动类型筛选。 |
| `startDate` | string | 可选 | 按日期查询时使用，格式 yyyyMMdd；省略时取 COROS 账号时区的今天。 |
| `endDate` | string | 可选 | 结束日期 yyyyMMdd；省略时与 startDate 相同。 |
| `limit` | integer | 可选 | 单次最多返回文件数，默认 5，最大 10。 |

**返回内容：** 文件名及对应的 FIT 下载链接。

**限制与提示**

- 请在运动结束并同步后，按用户明确要求或经用户同意导出 FIT 文件。
- 文件和下载链接共用额度，每位平台用户在 24 小时内最多获取 50 个文件。
- 可用数据和采样间隔取决于实际记录。

<a id="health"></a>

## 身体状态与恢复

<a id="查询每日平均心率--queryavgheartrate"></a>
<a id="queryavgheartrate"></a>
<a id="查询每日静息心率--queryrestingheartrate"></a>
<a id="queryrestingheartrate"></a>
<a id="查询每日平均压力--querystresslevel"></a>
<a id="querystresslevel"></a>
<a id="查询每日健康总览--querydailyhealthdata"></a>
<a id="querydailyhealthdata"></a>

### 查询每日健康数据与体重记录 · `queryDailyHealthData`

查看每日健康概览，或按指标查询一段时间内的变化。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `startDate` | string | 可选 | 开始日期，格式 yyyyMMdd。仅提供一个日期时查询当天。 |
| `endDate` | string | 可选 | 结束日期，格式 yyyyMMdd。指定日期时优先于 `days`。 |
| `days` | integer | 可选 | 最近天数，默认 7 天。查询体重时默认 30 天。 |
| `metrics` | string | 可选 | 每次选择一项。默认 `all` 汇总心率、压力、睡眠和步数，体重需单独选择 `weight`。 |

**返回内容：**

- `heartRate` 返回每日平均、最低和最高心率，以及当天测得的静息心率。
- `stress` 返回平均压力和四个压力等级的持续时间。
- `sleep` 返回睡眠概况，按起床日归属。
- `steps` 返回步数、消耗的卡路里和运动时长。
- `weight` 按日期从新到旧返回体重记录，单位为千克。

**限制与提示**

- 日期按 COROS 账号时区计算。体重记录每次最多查询 366 天，含起止日。

<a id="saveweight"></a>

### 记录体重 · `saveWeight`

在 COROS 中记录某天的体重。当天已有记录时，新值会覆盖原值。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `happenDay` | string | 必填 | 记录日期，格式 yyyyMMdd。按 COROS 账号时区计算，不能晚于今天。 |
| `weightKg` | number | 必填 | 体重，范围为 20–300 千克。以磅计量时需先换算为千克。 |

**返回内容：** 保存并核实后的日期和体重。若提示无法确认，请在 COROS App 中查看当天的记录。

**限制与提示**

- 若这条记录是最新一条，且更新时间晚于个人资料中的体重记录，COROS 会同步更新个人资料。

<a id="queryheartratetimeseries"></a>

### 查询全天心率 · `queryHeartRateTimeSeries`

查看一天内的心率变化，包括运动期间的心率。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `startDate` | string | 可选 | 开始日期，格式 yyyyMMdd。仅提供一个日期时查询当天。 |
| `endDate` | string | 可选 | 结束日期，格式 yyyyMMdd。指定日期时优先于 `days`。 |
| `days` | integer | 可选 | 未指定日期时查询的最近天数，默认 1 天。 |
| `cursor` | string | 可选 | 翻页时原样传入上次返回的 `Next cursor`，优先于日期和 `days`。 |

**返回内容：** 每小时一行，按分钟排列。某分钟内有运动心率数据时，显示该分钟运动心率的平均值，四舍五入取整。其余分钟保留日常心率的原始采样值。

**限制与提示**

- `-` 表示没有采样，`/` 分隔同一分钟内的多个读数，`+` 后的数字表示距该分钟开始时经过的秒数。
- 默认查询 COROS 账号时区的今天，每页返回一天。查看每日平均心率请使用 [`queryDailyHealthData`](#querydailyhealthdata) 的 `heartRate` 选项。

<a id="querysleepoverview"></a>

### 查询睡眠概览 · `querySleepOverview`

查询睡眠评分、主睡眠和小睡情况。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `startDate` | string | 可选 | 开始日期，格式 yyyyMMdd；仅提供 endDate 时查询该日。 |
| `endDate` | string | 可选 | 结束日期，格式 yyyyMMdd；省略时取 startDate；两日期均省略时按 days 查询。 |
| `days` | integer | 可选 | 最近查询天数；默认 7。 |

**返回内容：** 睡眠评分、主睡眠起止时间和时长、各睡眠阶段占比、清醒情况及小睡信息。查看每个阶段的起止时间，请使用 [`querySleepStages`](#querysleepstages)。

**返回示例**

```text
Sleep Overview

2026-10-15
Sleep Score: 91
Daily Sleep: 7h 57min (incl. naps)
Main Sleep (asleep): 7h 57min
Deep Sleep Ratio: 27%
Light Sleep Ratio: 41%
REM Ratio: 31%
Awake Time: 5 min
Main Sleep Window: 2026-10-15 00:28 - 2026-10-15 08:30
Naps Total: 0 min
```

**限制与提示**

- 日期按 COROS 账号时区的起床日计算：“昨晚”对应今天。用户明确指定的日期与 App 中该日期保持一致。
- 指定日期优先于 `days`；仅提供一个日期时查询当天。全天睡眠包含小睡。

<a id="querysleepstages"></a>

### 查询睡眠分期 · `querySleepStages`

查看主睡眠和小睡期间各个睡眠阶段的起止时间。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `startDate` | string | 可选 | 开始日期，格式 yyyyMMdd。仅提供一个日期时查询当天。 |
| `endDate` | string | 可选 | 结束日期，格式 yyyyMMdd。指定日期时优先于 `days`。 |
| `days` | integer | 可选 | 未指定日期时查询的最近天数，默认 1 天。 |
| `cursor` | string | 可选 | 翻页时原样传入上次返回的 `Next cursor`，优先于日期和 `days`。 |

**返回内容：** 每个区间的起止时间、时长及睡眠阶段。手动记录的区间会额外标注。阶段包括清醒（`awake`）、浅睡（`light`）、深睡（`deep`）和快速眼动（`rem`），也可能出现 `off`、`active` 或 `unclear`。

**限制与提示**

- 按 COROS 账号时区的起床日查询，昨晚的睡眠归在今天。每页最多覆盖 7 个起床日。

<a id="querysleephrv"></a>

### 查询睡眠 HRV · `querySleepHrv`

查看睡眠期间的心率变异性（HRV）及 COROS 评估。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `startDate` | string | 可选 | 开始日期，格式 yyyyMMdd；仅提供 endDate 时查询该日。 |
| `endDate` | string | 可选 | 结束日期，格式 yyyyMMdd；省略时取 startDate；两日期均省略时按 days 查询。 |
| `days` | integer | 可选 | 最近查询天数；默认 7，最多 7 天。指定日期时此参数不生效。 |

**返回内容：** 日均 HRV，以及可用的正常范围、评价和睡眠 HRV 曲线；HRV 数值单位为毫秒（ms）。

**限制与提示**

- 按最近天数查询时最多 7 天；指定日期优先于 `days`。
- 日期按 COROS 账号时区的起床日计算，“昨晚”对应今天。日均值和评价以返回的 COROS 评估为准。

<a id="queryhealthchecktimeseries"></a>

### 查询健康快测数据 · `queryHealthCheckTimeSeries`

查看指定时段内的所有完整健康快测记录，包括同一天的多次测量。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `startDate` | string | 可选 | 开始日期，格式 yyyyMMdd。仅提供一个日期时查询当天。 |
| `endDate` | string | 可选 | 结束日期，格式 yyyyMMdd。指定日期时优先于 `days`。 |
| `days` | integer | 可选 | 最近查询天数，默认 7 天，最多 7 天。 |

**返回内容：** 每次快测的测量时间及心率、心率变异性（HRV）、压力、呼吸频率和血氧饱和度等数据。

**限制与提示**

- 指定日期时仅返回范围内的快测，按 COROS 账号时区计算，含起止日最多 31 天。
- 按最近天数查询时，若期间没有完整快测，可能返回最近一次完整的历史快测，并标明实际测量日期。

<a id="querystresstimeseries"></a>

### 查询日内压力曲线 · `queryStressTimeSeries`

查看指定日期内的压力变化。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `startDate` | string | 可选 | 开始日期，格式 yyyyMMdd；仅提供 endDate 时查询该日。 |
| `endDate` | string | 可选 | 结束日期，格式 yyyyMMdd；省略时取 startDate；两日期均省略时按 days 查询。 |
| `days` | integer | 可选 | 最近查询天数；默认 1，最多 7 天。指定日期时此参数不生效。 |

**返回内容：** 压力随时间变化的数据，包含测量时间及可用的相关指标。

**限制与提示**

- 无论按日期还是最近天数查询，每次最多覆盖 7 天；指定日期优先于 `days`。

<a id="querymenstruationcycles"></a>

### 查询生理周期 · `queryMenstruationCycles`

查询生理周期状态、阶段、周期范围及备注。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `startDay` | integer | 可选 | 开始日期，整数 yyyyMMdd；省略或 0 时使用今天前 30 天。日期按 COROS 账号时区计算。 |
| `endDay` | integer | 可选 | 结束日期，整数 yyyyMMdd；省略或 0 时使用今天后 365 天。日期按 COROS 账号时区计算。 |

**返回内容：** 当前周期状态、下次经期日期、周期阶段及用户已记录的备注等可用信息。

<a id="training"></a>

## 训练计划与课程

<a id="查询体能评估--queryfitnessassessmentoverview"></a>
<a id="queryfitnessassessmentoverview"></a>
<a id="查询训练负荷评估--querytrainingloadassessment"></a>
<a id="querytrainingloadassessment"></a>
<a id="查询当前恢复状态--queryrecoverystatus"></a>
<a id="queryrecoverystatus"></a>
<a id="queryevolab"></a>

### 查询运动能力、训练负荷与恢复状态 · `queryEvoLab`

查看运动能力和恢复状态的变化，了解近期训练负荷。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `section` | string | 可选 | `overview`（默认）查询运动能力，`recovery` 查询恢复状态，`trainingLoad` 查询训练负荷。 |
| `startDate` | string | 可选 | 开始日期，格式 yyyyMMdd。仅提供一个日期时查询当天。 |
| `endDate` | string | 可选 | 结束日期，格式 yyyyMMdd。指定日期时优先于 `days`。 |
| `days` | integer | 可选 | 最近天数。`trainingLoad` 默认查询最近 7 天。 |

**返回内容：**

- `overview` 返回当前最大摄氧量、跑步能力、阈值配速、阈值心率和比赛成绩预测等。查询历史时，按天返回运动能力及训练负荷指标。
- `recovery` 返回当前恢复百分比、恢复程度和预计完全恢复时间。查询历史时，按天返回恢复百分比。
- `trainingLoad` 返回近期训练负荷评估、短期和长期负荷及负荷比。

**限制与提示**

- `overview` 和 `recovery` 省略日期和 `days` 时返回当前状态。提供日期或 `days` 时查询历史，按 COROS 账号时区计算，含起止日最多 366 天。
- `trainingLoad` 仅支持通过 `days` 选择时间范围，不能传入 `startDate` 或 `endDate`。

<a id="querytrainingschedule"></a>

### 查询训练日历 · `queryTrainingSchedule`

查询某天、本周或指定日期范围内已安排的课程。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `startDate` | string | 可选 | 开始日期 yyyyMMdd；两端均省略时查询当前周一至周日。 |
| `endDate` | string | 可选 | 结束日期 yyyyMMdd；仅提供 startDate 时查询当天，仅提供 endDate 时从今天查询；起止传反时交换。 |

**返回内容：** 按日期排列的训练安排，包括计划内课程和单独安排的课程。

**限制与提示**

- 默认查询本周；日期按 COROS 账号时区计算。
- 查询“有哪些计划”使用 `queryTrainingPlanLibrary`；查询“某天练什么”使用本工具。

<a id="querytrainingplanlibrary"></a>

### 查询训练计划列表 · `queryTrainingPlanLibrary`

查询已有训练计划，按执行状态、来源和周数筛选。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `statusList` | integer[] | 可选 | 0=未开始、1=进行中、2=已完成；默认 [1]。全部计划使用 [0,1,2]，不得传空数组。 |
| `planType` | string | 可选 | 来源筛选：official、custom、mcp。 |
| `weeks` | integer | 可选 | 按计划周数筛选。 |
| `cursor` | string | 可选 | 用于继续查询下一批结果；首次查询省略，后续使用上次返回的分页信息。 |

**返回内容：** 按更新时间排列的计划列表、计划状态、是否可修改，以及继续查询后续结果所需的信息。

**限制与提示**

- 默认只查询进行中的计划；查询全部状态时使用 `[0,1,2]`，不要传空列表。
- 每批最多 50 条，可继续查询后续结果；单批条数不代表计划总数。

<a id="querytrainingplandetails"></a>

### 查询训练计划详情 · `queryTrainingPlanDetails`

查看计划摘要、完整训练阶段和指定日期内的课程。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `planId` | string | 必填 | 从计划列表或创建结果取得的计划标识，按字符串传入。 |
| `startDay` | string | 可选 | 窗口开始日期 yyyyMMdd。 |
| `endDay` | string | 可选 | 窗口结束日期 yyyyMMdd；窗口最长 28 天。 |

**返回内容：** 计划摘要、训练阶段、指定日期内的课程、完成情况及可修改性说明。

**限制与提示**

- 每次最多返回 28 天的每日课程，默认查看 4 周；查看其他日期时需另行指定范围。
- 日期窗口只限制每日课程明细，计划摘要与阶段信息仍覆盖整个计划。修改前应读取详情，确认内容是否支持调整。

<a id="createtrainingplan"></a>

### 创建训练计划 · `createTrainingPlan`

将已设计好的多周计划保存到 COROS，并按指定开始日期执行。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `planInfo` | object | 必填 | 计划名称、说明、开始日期和周数。 |
| `phaseInfo` | object | 必填 | 完整的训练阶段安排。 |
| `courseList` | object[] | 必填 | 计划中的训练课程。 |

**返回内容：** 计划创建结果，包括开始日期、周数及后续查询所需的计划信息。

**限制与提示**

- 支持跑步、骑行和越野跑；计划长度为 4–16 个自然周，开始日期为 COROS 账号时区的今天至未来 14 天，包含边界。
- 创建时需指定开始日期；自然周按周一至周日计算，第一周可能不足 7 天。
- 创建前应检查已有安排；修改现有计划请使用 `updateTrainingPlan`。

<a id="updatetrainingplan"></a>

### 修改训练计划 · `updateTrainingPlan`

调整已有训练计划的课程、阶段或周数。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `planInfo` | object | 必填 | 需要修改的计划及更新后的计划信息。 |
| `courseList` | object[] | 条件必填 | 调整课程时提供完整的相关课程内容；与 phaseInfo 中的阶段安排至少提供一项。 |
| `phaseInfo` | object | 条件必填 | 调整阶段或周数时提供完整的阶段安排。 |

**返回内容：** 修改结果摘要，包括已更新或跳过的日期，以及计划周数的变化。

**限制与提示**

- 仅支持修改可编辑的进行中计划。若当前计划不可编辑，请先查看返回原因；可能需要在 COROS App 中开始或重新开始计划。
- 修改后仍须满足 4–16 个自然周。包含已完成课程的日期可能被跳过，应核对返回的修改结果。
- 修改前读取最新详情并保留不需改动的训练内容；退出计划请在 COROS App 中操作。

<a id="queryworkoutlibrary"></a>

### 查询课程库 · `queryWorkoutLibrary`

查找课程库中已保存的训练课程。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `sportType` | integer | 可选 | 训练课程编码，例如 1=跑步、2=骑行、3=游泳、4=力量、5=越野跑。 |
| `courseType` | string | 可选 | 来源筛选：official、custom、mcp。 |

**返回内容：** 按更新时间排列的课程列表、符合条件的总数及后续查询所需的课程信息。

**限制与提示**

- 最多展示 50 条，暂不支持分页；结果较多时可按运动类型或来源缩小范围。
- 可查询库中已有的游泳、力量等课程；创建与修改支持跑步、骑行和越野跑。查看某天已安排的课程请使用 `queryTrainingSchedule`。

<a id="queryworkoutdetails"></a>

### 查看库内课程详情 · `queryWorkoutDetails`

查看课程库中一节课程的训练内容。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `workoutId` | string | 必填 | 从课程库或创建结果取得的课程标识，按字符串传入。 |

**返回内容：** 课程名称、运动类型、训练内容，以及是否支持修改和不可修改原因。

**限制与提示**

- 修改库内课程前应先读取详情。查看某天的课程请使用 `queryScheduledWorkoutDetails`。

<a id="createsingleworkout"></a>

### 创建库内课程 · `createSingleWorkout`

创建一节训练课程并保存到课程库。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `course` | object | 必填 | 完整课程内容，包括名称、运动类型、训练段和训练目标。 |

**返回内容：** 课程保存结果及后续查询所需的课程信息。

**限制与提示**

- 每次创建一节课程，支持跑步、骑行和越野跑。
- 本工具只保存到课程库。直接在某天创建课程使用 `createScheduledWorkout`；修改已有课程使用 `updateWorkoutDetails`。

<a id="updateworkoutdetails"></a>

### 修改库内课程 · `updateWorkoutDetails`

修改课程库中支持编辑的训练课程。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `workoutId` | string | 必填 | 从课程库或创建结果取得的课程标识，按字符串传入。 |
| `course` | object | 必填 | 完整课程内容，包括名称、运动类型、训练段和训练目标。 |

**返回内容：** 库内课程的修改结果。

**限制与提示**

- 支持跑步、骑行和越野跑。先查询详情，确认课程可修改，并提交完整的调整后内容。
- 修改课程库内容不会同步改变已经安排到日历的课程。删除课程请在 COROS App 中操作。

<a id="scheduleworkout"></a>

### 将库内课程安排到日期 · `scheduleWorkout`

将课程库中的一节已有课程安排到指定日期。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `workoutId` | string | 必填 | 从课程库或创建结果取得的课程标识，按字符串传入。 |
| `date` | string | 必填 | 单个日期 yyyyMMdd；COROS 账号时区的今天至今天后 90 天，包含边界。 |

**返回内容：** 课程安排结果，以及当天已有其他训练的提示。

**限制与提示**

- 每次安排一节课程到一个日期；可选日期为今天至未来 90 天，按 COROS 账号时区计算，包含边界。
- 支持安排库中已有的游泳、力量等课程。同一课程已在当天时，不会再次添加；重复添加需在 App 中操作。
- 修改该日期的课程使用 `updateScheduledWorkout`；移动或移除日历课程请在 COROS App 中操作。

<a id="createscheduledworkout"></a>

### 在指定日期新建课程 · `createScheduledWorkout`

直接在指定日期创建一节新的独立课程。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `date` | string | 必填 | 单个日期 yyyyMMdd；COROS 账号时区的今天至今天后 90 天，包含边界。 |
| `course` | object | 必填 | 完整课程内容，包括名称、运动类型、训练段和训练目标。 |

**返回内容：** 课程创建与安排结果，以及当天已有其他训练的提示。

**限制与提示**

- 每次创建一节课程，支持跑步、骑行和越野跑。日期为今天至未来 90 天，按 COROS 账号时区计算，包含边界。
- 课程直接加入训练日历，不会同时保存到课程库。

<a id="queryscheduledworkoutdetails"></a>

### 查看日历课程详情 · `queryScheduledWorkoutDetails`

读取某天已安排的一节独立课程。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `date` | string | 必填 | 从日历定位到的课程日期，格式 yyyyMMdd。 |
| `idInPlan` | string | 必填 | 从训练日历或排期结果取得的该日课程标识，按字符串传入；不要使用课程库标识。 |

**返回内容：** 该日课程的内容、完成情况，以及是否支持修改和不可修改原因。

**限制与提示**

- 适用于单独安排的课程；计划内课程请使用 `queryTrainingPlanDetails`。
- 已完成、日期已过或内容不受支持的课程可能无法修改，具体以返回说明为准。

<a id="updatescheduledworkout"></a>

### 修改日历课程 · `updateScheduledWorkout`

调整某天单独安排且支持修改的课程。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `date` | string | 必填 | 从日历定位到的课程日期，格式 yyyyMMdd。 |
| `idInPlan` | string | 必填 | 从训练日历或排期结果取得的该日课程标识，按字符串传入；不要使用课程库标识。 |
| `course` | object | 必填 | 完整课程内容，包括名称、运动类型、训练段和训练目标。 |

**返回内容：** 该日课程的修改结果及后续查询所需的最新课程信息。

**限制与提示**

- 支持跑步、骑行和越野跑。先查询该日课程详情，确认可修改，并提交完整的调整后内容。
- 只修改该日期的课程，不改变课程库内容；计划内课程使用 `updateTrainingPlan`。
- 不支持改期或移除，这些操作请在 COROS App 中完成。

<a id="路线"></a>
<a id="routes"></a>

## 路线与地图标记

<a id="queryroutes"></a>

### 查询路线与下载 GPX 文件 · `queryRoutes`

不传参数时列出最近保存的路线。选定路线后，传入其 `routeId` 下载 GPX 文件。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `cursor` | string / integer | 可选 | 原样传入上一页返回的 `Next cursor`，继续查询更早的路线。 |
| `routeId` | string / integer | 可选 | 要下载的路线标识，取自路线列表。 |

**返回内容：** 路线列表按从新到旧排列，包含路线名称、标识、运动类型、距离、累计上升和下降以及创建日期等。指定 `routeId` 时返回 GPX 附件和下载链接。

**限制与提示**

- `cursor` 和 `routeId` 不能同时使用。建议以字符串传入，避免长数字丢失精度。

<a id="uploadroutefile"></a>

### 上传路线文件 · `uploadRouteFile`

将 GPX 或 KML 路线文件导入 COROS App，供后续同步至手表导航。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `fileName` | string | 必填 | 原始文件名，须包含 `.gpx` 或 `.kml` 扩展名。 |
| `fileContent` | string | 必填 | 文件完整的原始 XML 文本，不得截断或改写。 |
| `routeType` | integer | 必填 | 路线类型：1=骑行；2=步行、跑步、越野跑或徒步。 |
| `routeName` | string | 可选 | App 中显示的路线名称；默认使用不含扩展名的文件名，超过 95 个字符时自动截短。 |

**返回内容：** 文件接受结果，包含路线名称、文件格式、路线类型、轨迹点数和距离（km）；失败时返回原因。

**限制与提示**

- 每次上传一个 GPX 或 KML 文件，文件中至少包含 2 个轨迹点。
- 返回“已接受”仅表示文件已提交处理，不代表导入已完成。路线通常会在几分钟后出现在 COROS App 的路线列表中；若未出现，可能是文件中的轨迹格式无法解析。
- 导入后需在 COROS App 中将路线同步至手表，本工具不直接同步手表。
- 同一文件对应的路线仍在 App 中或正在处理时，不能重复上传；在 App 中删除原路线后可再次导入。
- 文件大小和上传次数受限；超限时请按返回的限制提示处理。

<a id="querymapmarkers"></a>

### 查询地图标记点 · `queryMapMarkers`

查看保存在 COROS 地图上的所有标记点，或仅查看收藏的标记点。支持获取标记点关联的照片、视频、文字笔记及运动记录等信息。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `favoritesOnly` | boolean | 可选 | 设为 `true` 仅返回收藏的标记点。设为 `false` 或省略时返回全部。 |

**返回内容**

| 信息类别 | 具体内容 |
|---|---|
| 基础信息 | 标记点名称、类型、收藏状态及创建日期 |
| 地理位置 | 经纬度、海拔、城市及详细地址 |
| 文字笔记 | 用户手动输入的文字笔记及语音转写后保存的笔记 |
| 多媒体信息 | 标记点关联的照片、视频下载链接，支持多个附件 |
| 关联运动 | 关联运动的活动标识（`labelId`）、运动类型及运动名称 |
| 水情信息 | 水深、水色及水温等 |

**限制与提示**

- 户外运动过程中保存的标记点，在运动结束并成功同步后，可通过该工具查询，无需单独收藏。
- 各项信息根据实际记录情况返回。
- 照片和视频的临时签名下载链接有效期为 48 小时，过期后可重新查询获取。
- 暂不支持获取原始录音文件。
- 可通过关联运动的 `labelId` 进一步查询对应的运动记录。
- 查询某次运动过程中记录的标记点，请使用 [`queryActivityMarkers`](#queryactivitymarkers)。

<a id="profile"></a>

## 个人资料与设备

<a id="queryuserinfo"></a>

### 查询个人资料 · `queryUserInfo`

查询当前授权账号的基本资料。

**主要参数**

无需参数。

**返回内容：** 身高、体重、生日、性别等账号中已有的个人资料。

<a id="querydevices"></a>

### 查询绑定设备 · `queryDevices`

查看当前授权账号绑定的 COROS 设备。

**主要参数**

无需参数。

**返回内容：** 账号绑定的 COROS 设备及其名称等信息。

<a id="feedback"></a>

## 意见反馈

<a id="submitfeedback"></a>

### 提交问题反馈与产品建议 · `submitFeedback`

将用户的问题反馈或产品建议提交给 COROS。

**主要参数**

| 参数 | 类型 | 要求 | 说明 |
|---|---|---|---|
| `feedbackType` | integer | 必填 | `1` 表示问题反馈，`2` 表示产品建议。 |
| `description` | string | 必填 | 用户的反馈原文，保留原始表述。 |

**返回内容：** 提交成功后返回反馈编号。COROS 团队将跟进处理。

**限制与提示**

- 同一账号在短时间内重复提交相同内容时，会返回原反馈编号。
