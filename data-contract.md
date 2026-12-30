# 天气推荐数据契约（草案）

前端只读取后端已融合的目的地推荐结果，不直接访问第三方天气服务。

## `GET /v1/destinations/recommendations`

建议参数：

- `startDate`、`endDate`：旅行日期区间
- `condition`：`all_sunny`、`mostly_sunny`、`dry`、`rainy`
- `province`：行政区筛选
- `temperatureMin`、`temperatureMax`
- `maxRainProbability`
- `sort`：`weather_score`、`tourism_score`、`confidence`

每个目的地建议返回：

```json
{
  "id": "dali",
  "name": "大理",
  "province": "云南",
  "location": { "latitude": 25.6065, "longitude": 100.2676, "elevation": 1976 },
  "weatherScore": 94,
  "confidence": 0.87,
  "confidenceLabel": "high",
  "tourismScore": 96,
  "summary": "两天白天均晴朗，来源一致性高",
  "metrics": {
    "sunnyDayCount": 2,
    "dayCount": 2,
    "clearTravelHourRatio": 0.88,
    "maxRainProbability": 0.08,
    "temperatureMin": 17,
    "temperatureMax": 26,
    "maxWindLevel": 2
  },
  "forecastDays": [],
  "sources": {
    "count": 3,
    "agreement": 0.91,
    "updatedAt": "2026-09-07T10:00:00+08:00"
  }
}
```

## 评分边界

- `weatherScore` 表达旅行时段的天气适宜度，不混入可信度。
- `confidence` 综合来源一致性、集合离散度、数据新鲜度、预报提前量和历史回测表现。
- 日级天气必须由当地白天旅行时段的逐小时数据聚合，不能只依赖供应商返回的中文天气描述。
- 极端天气预警应作为硬性风险字段，必要时直接阻止推荐。
