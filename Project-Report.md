# Grafana dashboard

![](https://github.com/VolkovTech/clickhouse-stocks-analytics/blob/main/.document/img/grafana_dashboard.png)

## Max High prices [TOP 10]

![](https://github.com/VolkovTech/clickhouse-stocks-analytics/blob/main/.document/img/1_max_high.png)


```sql
SELECT
    $timeSeries as t,
    company,
    max(high) as high
FROM $table

WHERE $timeFilter and company in ('YHWSRMQ', 'JRPGDJ', 'WEDS', 'TDYBR', 'CND', 'XVK', 'BVCOQF', 'BFSDSU', 'DSUPZU', 'CLFMUWK')

GROUP BY
    t,
    company
ORDER BY high desc

```

## High-Low Diff [TOP 10]

![](https://github.com/VolkovTech/clickhouse-stocks-analytics/blob/main/.document/img/2_diff.png)


```sql
SELECT
    $timeSeries as t,
    company,
    round(abs(high - low), 5) as diff_high_low
FROM $table

WHERE
    $timeFilter
    and company in ('YHWSRMQ','JRPGDJ','WEDS','TDYBR','CND','XVK','BVCOQF','BFSDSU','DSUPZU','CLFMUWK')
GROUP BY
    t,
    company,
    high,
    low
ORDER BY diff_high_low desc

```

## Volume

![](https://github.com/VolkovTech/clickhouse-stocks-analytics/blob/main/.document/img/3_volume.png)

```sql
SELECT
    $timeSeries as t,
    company,
    SUM(volume) as volume
FROM $table

WHERE
    $timeFilter
    and company in ($company)
GROUP BY
    t,
    company
ORDER BY volume desc
```

## Max High prices [TOP 10]

```sql

```


## Max High prices [TOP 10]

```sql

```


# Android application

# ClickHouse effectiveness

# Conclusion