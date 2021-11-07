- **Type**: API docs
- **Authors**: Andrey Volkov
- **Version**: 1.0

## Abstract

This is a description of API for `ClickHouse Stocks Analytics Reader` backend application used in Android application.

## Companies Controller

### `/companies`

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


## Stocks Controller

### `/stocks`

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

### `/stocks/aggregation`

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
