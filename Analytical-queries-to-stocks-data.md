Analytical queries to stocks data

1) Select all low prices for all companies for specified date range
```
select company, low
from stocks_analytics.stocks
where date > '2012-08-14' and date < '2012-08-21';
```
2) Select average difference between high and low prices and open and close prices for specified range
```
select company, abs(high-low) as dif_high_low, abs(close-open) as dif_close_open
from stocks_analytics.stocks
where date > '2012-08-14' and date < '2012-12-15'
order by dif_high_low, dif_close_open
limit 100
```
3) Select average high price for specified company and specified time range
```
select company, avg(high) as average_high_sum
from stocks_analytics.stocks
where date > '2012-08-14' and date < '2012-12-15'
group by company;
```
4) Select the total volume for specified company monthly
```
select company, SUM(volume), toYYYYMM(toStartOfMonth(date)) as year_month from stocks_analytics.stocks
where company == 'KO'
group by toStartOfMonth(stocks_analytics.stocks.date), stocks_analytics.stocks.company
order by toStartOfMonth(stocks_analytics.stocks.date)
```
5) Select top 10 sold companies by volume
```
select company, sum(volume) as total_volume
from stocks_analytics.stocks
group by company
order by total_volume desc
limit 10;
```
6) Select top 100 companies with the highest estimated turnover
```
select company, volume*sum(low+high)/2 as turnover
from stocks_analytics.stocks
group by company, volume
order by turnover desc
limit 100
```
7) Select all the highest rates of all companies in the Q4 2012
```
select company, max(high) as highest
from stocks_analytics.stocks
where date > '2012-10-01' and date < '2012-12-31'
group by company
order by highest desc
```