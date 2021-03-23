空值处理
---
* `ifnull(列名，0)`将某列null变0

case 条件
---
* Case when then 中 and 拼接条件
 ```
 Case when (e.all_trainnum>0 and g.startend_trainnum>0)then g.startend_trainnum/e.all_trainnum else 0 end as startend_percent
 ```

行列互转
---
* 列转行
  ```
  select a.from_station_telecode,a.to_station_telecode,0 weekday,a.weekday0 as p from
  (select * from jnc_hb_weekday1_rowtocol where weekday1=1 and weekday0<0.9) a
  union
  select a.from_station_telecode,a.to_station_telecode,1 weekday,a.weekday1 as p from
  (select * from jnc_hb_weekday1_rowtocol where weekday1=1 and weekday0<0.9) a
  ```
* 行转列
  ```
  select a.from_station_telecode,a.to_station_telecode,
  max(case when a.month=6 then a.hb_month_percent else -1 end) as month6,
  max(case when a.month=7 then a.hb_month_percent else -1 end) as month7,
  max(case when a.month=8 then a.hb_month_percent else -1 end) as month8,
  max(case when a.month=9 then a.hb_month_percent else -1 end) as month9,
  max(case when a.month=10 then a.hb_month_percent else -1 end) as month10,
  max(case when a.month=11 then a.hb_month_percent else -1 end) as month11,
  max(case when a.month=12 then a.hb_month_percent else -1 end) as month12
  from (select * from jnc_hb_everymonth1 where from_station_telecode='NKH' and to_station_telecode='SHH') a
  group by a.from_station_telecode,a.to_station_telecode;
  ```