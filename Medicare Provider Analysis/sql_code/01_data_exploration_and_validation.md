-- Aggregates provider metrics by city, state, DRG, and RUCA. Used in Tableau to support benchmarking for cities associated with multiple RUCA classifications.
```
select distinct
  provider_city,
  provider_state,
  provider_ruca,
  provider_ruca_desc
from hospital_data;
```
-- Identifying cities associated with multiple RUCA codes.
```
with duplicate_cities as (
	select
	  provider_city,
	  provider_state,
	  count (distinct provider_ruca) as ruca_count
	from hospital_data
	group by
	  provider_city,
	  provider_state
	having count(distinct provider_ruca) > 1
)
select distinct
  h.provider_city,
  h.provider_state,
  h.provider_name,
  h.provider_ruca
from hospital_data h
join duplicate_cities d
  on h.provider_city = d.provider_city
  and h.provider_state = d.provider_state
order by
   h.provider_state,
    h.provider_city,
    h.provider_ruca,
    h.provider_name;
```
--Identifying duplicated cities associated with unknown RUCA codes
```
with duplicate_cities as (
  select
    provider_city,
    provider_state
  from hospital_data
  group by 
    provider_city,
    provider_state
  having count(distinct provider_ruca) > 1
)
select
  h.provider_city,
  h.provider_state,
  h.provider_ruca,
  h.drg_cd,
  count(distinct h.provider_name) as provider_count,
  round(avg(h.total_dchrgs),2) as avg_discharges,
  round(avg(h.avg_covered_chrgs),2) as avg_submitted_charge,
  round(avg(h.avg_total_payments),2) as avg_total_payment,
  round(avg(h.avg_medicare_payments),2) as avg_medicare_payment
from hospital_data h
join duplicate_cities d
  on h.provider_city = d.provider_city
  and h.provider_state = d.provider_state
where h.provider_ruca <> 99
group by
  h.provider_city,
  h.provider_state,
  h.provider_ruca,
  h.drg_cd
order by
  h.provider_city,
  h.provider_state,
  h.drg_cd,
  h.provider_ruca;
```
--Created a bridge table to account for cities with multiple ruca codes
```
select distinct
  provider_city,
  provider_state,
  provider_ruca
from hospital_data
where provider_ruca <> 99;
```

