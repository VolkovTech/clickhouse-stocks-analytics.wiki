The project for "Advanced Databases" class on "System and Software Engineering" master program at HSE University.


## Table of Contents

- [Project Proposal](#project_proposal)
- [Applications](#applications)
- [Database Design](#database-design)
- [Grafana](#grafana)
- [Android Application](#android-application)
- [ClickHouse effectiveness](#clickHouse-effectiveness)
- [Conclusion](#conclusion)

<a href="#project_proposal"></a>
## Project proposal

### Project goal
To demonstrate the possibilities of OLAP DBMS ClickHouse for storing and processing stock data
of companies from S&P 500 rating using Grafana and Android application.

### Group members
- Andrey Volkov
- Asgar Zagitov
- Alina Kolchanova
- Liana Batalova

### Project description

The project allows users to see stocks data from S&P 500 rating in two formats: Grafana dashboard
and Android App. The data is stored in DBMS ClickHouse.

### Components
The project consists of several applications/servers:

- **ClickHouse server** - main server of ClickHouse DBMS
- **ClickHouse metrics exporter**
- **Prometheus** - storage for ClickHouse metrics
- **Grafana** - tool for visualization stocks time series
- **Loader** - back-end application that saves data to ClickHouse in real time
- **Reader** - back-end application that executes queries in ClickHouse by requests from Android
- **Android App** - application that shows stats & charts based on the result from Reader

### Data
Data: S&P 500 stock data ([Kaggle link](https://www.kaggle.com/kp4920/s-p-500-stock-data-time-series-analysis/data?select=all_stocks_5yr.csv)).

### Applications functionalities

- Loader
  1. loads dataset of S&P 500 stock data
  2. inserts the data to ClickHouse server

- Reader
  1. receives requests from Android App
  2. selects data from ClickHouse
  3. map data to special format
  4. returns data to Android App

### UI functionalities

The user will be provided with 2 interfaces to access stocks data stored in ClickHouse - Grafana & Android App. The functionality of these interfaces will be the following:

1. user selects the date range
2. user selects the companies (one or more in the list of 500 companies)
3. user discover the charts on open, high, low, close prices for selected companies

### Android application screens

Stocks analytics for single company:

1. user selects dateStart, dateEnd, company, columns
2. application shows charts for selected columns

Aggregated analytics for single company:

1. user selects dateStart, dateEnd, company, aggregate function
2. application shows result of aggregate function for each column

### Project planning

- 1 week - prepare project infrastructure
- 2 weeks - design ClickHouse tables (check different options and make the most effective design decision)
- 1 week - develop Loader application
- 1 week - develop Reader application
- 1 weeks - develop Android application
- 1 week - test all project components

<a href="#applications"></a>
## Applications

- **Type**: API docs
- **Authors**: Andrey Volkov
- **Version**: 1.0

This is a description of API for `ClickHouse Stocks Analytics Reader` backend application used in Android application.

### Companies Controller

#### `/companies`

**Description**: Return list of distinct companies from ClickHouse.

**Method**: `GET`

**Response**: `List<CompanyDto>`

```json
[
  {
    "name": "MMM"
  }, 
  {
    "name": "APPL"
  }
]
```

### Stocks Controller

#### `/stocks`

**Description**: Return list of stocks by specified parameters.

**Method**: `GET`

**Body**: `StocksSearchDto`

```json
{
  "dateStart": "2015-08-13",
  "dateEnd": "2015-09-20",
  "companies": [
    "MMM",
    "APPL"
  ],
  "columns": [
    "OPEN",
    "HIGH",
    "LOW",
    "CLOSE",
    "VOLUME"
  ]
}
```

Note: `columns` property presented as enum, `companies` - regular string.

**Response**: `Map<String, List<StockDto>`, map used for grouping result by company name.

```json
{
  "MMM": [
    {
      "date": "2012-08-13",
      "open": 92.29,
      "high": 92.59,
      "low": 91.74,
      "close": 92.4,
      "volume": 2075391.0
    },
    {
      "date": "2012-08-14",
      "open": 92.29,
      "high": 92.59,
      "low": 91.74,
      "close": 92.4,
      "volume": 2075391.0
    }
  ],
  "APPL": [
    {
      "date": "2012-08-13",
      "open": 92.29,
      "high": 92.59,
      "low": 91.74,
      "close": 92.4,
      "volume": 2075391.0
    },
    {
      "date": "2012-08-14",
      "open": 92.29,
      "high": 92.59,
      "low": 91.74,
      "close": 92.4,
      "volume": 2075391.0
    }
  ]
}
```

#### `/stocks/aggregation`

**Description**: Return aggregated result of stocks for each column in database.

**Method**: `GET`

**Body**: `StocksAggregatedSearchDto`

```json
{
  "dateStart": "2015-08-13",
  "dateEnd": "2015-09-20",
  "companies": [
    "MMM",
    "APPL"
  ],
  "function": "QUANTILE_95"
}
```

Note: `function` property presented as enum, `companies` - regular string.

```kotlin
enum class AggregateFunction {
    COUNT,
    MIN,
    MAX,
    SUM,
    AVG,
    QUANTILE_50,
    QUANTILE_75,
    QUANTILE_90,
    QUANTILE_95,
    QUANTILE_99   
}
```

**Response**: `Map<String, AggregatedResultDto`, map used for grouping result by company name.

```json
{
  "MMM": {
    "function": "QUANTILE_95",
    "open": 92.29,
    "high": 92.59,
    "low": 91.74,
    "close": 92.4,
    "volume": 2075391.0
  }
}
```

<a href="#database-design"></a>
## Database Design

```sql
CREATE DATABASE IF NOT EXISTS stocks_analytics;

CREATE OR REPLACE TABLE stocks_analytics.stocks (
    company LowCardinality(String),
    date Date CODEC(DoubleDelta, ZSTD(16)),
    open Float32 CODEC(Gorilla, ZSTD(16)),
    high Float32 CODEC(Gorilla, ZSTD(16)),
    low Float32 CODEC(Gorilla, ZSTD(16)),
    close Float32 CODEC(Gorilla, ZSTD(16)),
    volume Float32 CODEC(Gorilla, ZSTD(16))
) ENGINE = MergeTree()
PARTITION BY toStartOfYear(date)
PRIMARY KEY (company, date)
ORDER BY (company, date);
```

Column description: 

- `company` 
  - name of the company in S&P 500 rating, e.g.: MMM, APPL
  - `LowCardinality(String)` - name is a string that has limited number of possible values, so [LowCardinality](https://clickhouse.com/docs/ru/sql-reference/data-types/lowcardinality/) was chosen as a type of column

- `date`
  - date of the S&P 500 rating observation, e.g.: 2016-08-17
  - `Date CODEC(DoubleDelta, ZSTD(16))` - [DoubleDelta](https://clickhouse.com/docs/ru/sql-reference/statements/create/table/#create-query-specialized-codecs) was used as efficient codec for working with dates, [ZSTD](https://clickhouse.com/docs/ru/sql-reference/statements/create/table/#create-query-common-purpose-codecs) with level of 16 was used in order to maximize compression for date column

- `open`
  - open price in S&P 500 rating for particular company

- `high`
  - the highest price during the day in S&P 500 rating for particular company

- `low`
  - the lowest price during the day in S&P 500 rating for particular company

- `close`
  - close price in S&P 500 rating for particular company

- `volume`
  - number of total stocks in S&P 500 rating for particular company

Every column with float value has type `Float32 CODEC(Gorilla, ZSTD(16))` - [Gorilla](https://clickhouse.com/docs/ru/sql-reference/statements/create/table/#create-query-specialized-codecs) codec was used in order to maximize compression for time series, codec [ZSTD](https://clickhouse.com/docs/ru/sql-reference/statements/create/table/#create-query-common-purpose-codecs) with level of 16 was used in order to maximize compression as well

`PARTITION BY toStartOfYear(date)` - partitioning of the data was implemented by year since we have data points for many years

`PRIMARY KEY (company, date)` - combined primary key via company and date columns

`ORDER BY (company, date)` - order is implemented via company and date columns

As a result, even in large datasets we expect decent influence of ClickHouse compression.

### Sample data

```sql
insert into stocks_analytics.stocks (company, date, open, high, low, close, volume) values
('MMM', '2016-08-12', 181.47, 181.47, 179.9, 180.27, 1232856);

insert into stocks_analytics.stocks (company, date, open, high, low, close, volume) values
('MMM', '2016-08-15', 181.0, 181.39, 180.46, 180.56, 1268247);

insert into stocks_analytics.stocks (company, date, open, high, low, close, volume) values
('MMM', '2016-08-16', 180.12, 180.33, 179.21, 179.25, 1363554);

insert into stocks_analytics.stocks (company, date, open, high, low, close, volume) values
('MMM', '2016-08-17', 178.67, 180.09, 178.32, 179.87, 1358528);

insert into stocks_analytics.stocks (company, date, open, high, low, close, volume) values
('MMM', '2016-08-18', 179.7, 179.7, 178.58, 179.18, 1088677);
```

<a href="#grafana"></a>
## Grafana

Here we created grafana dashboard that shows different possible analytics queries.

Docs on how to run this dashboard locally: https://github.com/VolkovTech/clickhouse-stocks-analytics/tree/main/.docker

![](https://github.com/VolkovTech/clickhouse-stocks-analytics/blob/main/.document/img/grafana_dashboard.png)

### Max High prices [TOP 10]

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

This panel shows max high prices in US dollars for TOP 10 companies in randomly generated dataset.

### High-Low Diff [TOP 10]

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

This panel shows the difference between high and low prices in US dollars for TOP 10 companies in randomly generated dataset. The data is not that representative, but the select itself is rather complex.

### Volume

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

This panel shows the volume in US dollars for selected companies.

### Avg Open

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

This panel shows average open price in US dollars for selected companies.


### Open quantile 0.75 [$company]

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

This panel shows quantile 0.75 for open prices in US dollars for selected companies.

### Low quantile 0.75 [$company]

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

This panel shows quantile 0.75 for low prices in US dollars for selected companies.

The majority of the queries are rather complex but it executes almost immediately in grafana which indicates of a decent ClickHouse performance.

<a href="#android-application"></a>
## Android Application

<a href="#clickHouse-effectiveness"></a>
## ClickHouse effectiveness

<a href="#conclusion"></a>
## Conclusion
