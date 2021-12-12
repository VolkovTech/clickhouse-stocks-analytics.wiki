# Applications

# Infrastructure

# Database design

### Create statement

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