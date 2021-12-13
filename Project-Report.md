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

## Avg Open

![](https://github.com/VolkovTech/clickhouse-stocks-analytics/blob/main/.document/img/4_avg_open.png)

```sql
SELECT
    $timeSeries as t,
    company,
    avg(open) as open
FROM $table

WHERE
    $timeFilter
    and company in ($company)
GROUP BY
    t,
    company
ORDER BY open desc
```


## Open quantile 0.75 [$company]

![](https://github.com/VolkovTech/clickhouse-stocks-analytics/blob/main/.document/img/5_open_75.png)

```sql
SELECT
    $timeSeries as t,
    company,
    quantile(0.75)(high) as high
FROM $table

WHERE
    $timeFilter
    and company in ($company)
GROUP BY
    t,
    company
ORDER BY high desc

```

## Low quantile 0.75 [$company]

![](https://github.com/VolkovTech/clickhouse-stocks-analytics/blob/main/.document/img/6_low_95.png)

```sql
SELECT
    $timeSeries as t,
    company,
    quantile(0.75)(low) as low
FROM $table

WHERE
    $timeFilter
    and company in ($company)
GROUP BY
    t,
    company
ORDER BY low desc

```


# Android application

# ClickHouse effectiveness

# Conclusion