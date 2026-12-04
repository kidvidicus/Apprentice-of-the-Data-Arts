-- Aggregates average charges, payments, and discharges
by DRG nationally.
Used in Tableau for state-to-national comparisons.
```
create view drg_national_averages as 
select
  drg_cd,
  drg_desc,
  round(avg(avg_covered_chrgs),2) as avg_submitted_charge,
  round(avg(avg_total_payments),2) as avg_total_payment,
  round(avg(avg_medicare_payments),2) as avg_medicare_payment,
  round(avg(total_dchrgs),2) as avg_discharges
from hospital_data
group by
  drg_cd,
  drg_desc;
```

-- Aggregates average charges, payments, and discharges
by DRG and provider state.
Used in Tableau for state-to-national comparisons.
```
create view drg_state_averages as
select
  provider_state,
  drg_cd,
  drg_desc,
  round(avg(avg_covered_chrgs),2) as avg_submitted_charge,
  round(avg(avg_total_payments),2) as avg_total_payment,
  round(avg(avg_medicare_payments),2) as avg_medicare_payment,
  round(avg(total_dchrgs),2) as avg_discharges
from hospital_data
group by
  provider_state,
  drg_cd,
  drg_desc;
```
-- Aggregates average charges, payments, and discharges
by DRG and provider ruca.
Used in Tableau for ruca-to-national comparisons.
```
create view drg_ruca_averages as
select
  provider_ruca,
  provider_ruca_desc,
  drg_cd,
  drg_desc,
  round(avg(avg_covered_chrgs),2) as avg_submitted_charge,
  round(avg(avg_total_payments),2) as avg_total_payment,
  round(avg(avg_medicare_payments),2) as avg_medicare_payment,
  round(avg(total_dchrgs),2) as avg_discharges
from hospital_data
group by
  provider_ruca,
  provider_ruca_desc,
  drg_cd,
  drg_desc;
```
-- Aggregates average charges, payments, and discharges
by DRG and provider city.
Used in Tableau for city-to-state and city-to-national comparisons.
```
create view drg_city_averages as
select
  provider_city,
  provider_state,
  drg_cd,
  drg_desc,
  round(avg(avg_covered_chrgs),2) as avg_submitted_charge,
  round(avg(avg_total_payments),2) as avg_total_payment,
  round(avg(avg_medicare_payments),2) as avg_medicare_payment,
  round(avg(total_dchrgs),2) as avg_discharges
from hospital_data
group by
  provider_city,
  provider_state,
  drg_cd,
  drg_desc;
```
```
create view bridge_ruca_city_state as
select distinct
  provider_city,
  provider_state,
  provider_ruca
from hospital_data
where provider_ruca <> 99;
```
```
 create view providers as
 select
  provider_ccn,
  provider_name,
  provider_city,
  provider_state,
  provider_ruca,
  drg_cd,
  total_dchrgs,
  avg_covered_chrgs as avg_submitted_charges,
  avg_total_payments,
  avg_medicare_payments
from hospital_data;
```
