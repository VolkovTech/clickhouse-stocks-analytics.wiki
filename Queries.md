1) Select all LOW prices for all companies for specified date range

```
select company, low
from stocks_analytics.stocks
where date > '2012-08-14' and date < '2012-08-21';
```
2) Select average difference between high and low prices and open and close prices
3) Select average high price for specified company and specified time range
4) Select the total volume for specified company monthly
```
select company, SUM(volume), toYYYYMM(toStartOfMonth(date)) as year_month from stocks_analytics.stocks
where company == 'KO'
group by toStartOfMonth(stocks_analytics.stocks.date), stocks_analytics.stocks.company
order by toStartOfMonth(stocks_analytics.stocks.date)
```
5) Select top sold companies by volume
6) Select top companies with the highest estimated turnover