序号函数
---
* row_number()
```
select m_focus ,from_station_telecode,to_station_telecode,simple_class 
from (select *,row_number() over(partition by res_class order by trainnums desc ) as rown from jnc_hb_result) a 
where a.rown<=10 and a.res_class is not null order by a.res_class;
```

前后函数
---
* lag() 前x行 & lead() 后x行
```
CREATE PROCEDURE "insert_into_kp30_left_hour_2019"(everyday  datetime)
begin
    insert into jnc_tozero_
    (with c as (select *,m.check_date+interval time_to_sec(m.from_station_time) minute as train_starttime from (select l.*,row_number() over (partition by l.from_station_telecode,l.to_station_telecode,l.train_code,l.check_date,l.seat_type_code order by l.lbc_count desc,l.fetch_time_s) as new_index from (select lbc_count,fetch_time_s,from_station_telecode,to_station_telecode, train_code,check_date,seat_type_code,from_station_time from syzndb.kp30_left_monitor_bak2019 where lbc_count>=0 and check_date=everyday) l) m where m.new_index=1)
select c.*,f.maxtime_tozero,f.mintime_tozero from c
left join
(select b.train_code,b.check_date,b.from_station_telecode,b.to_station_telecode,b.seat_type_code,max(b.fetch_time_s) maxtime_tozero,min(b.fetch_time_s) mintime_tozero from
(select a.train_code,a.check_date,a.from_station_telecode,a.to_station_telecode,a.seat_type_code,to_date(c.fetch_time_s,'YYYY-MM-DD HH24:MI:SS') as fetch_max_time,c.lbc_count as max_lbc_count,a.pre_lbc,a.lbc_count,a.next_lbc,a.fetch_time_s,a.from_station_time from
(select *,lag(lbc_count,1) over(partition by train_code,check_date,from_station_telecode,to_station_telecode,seat_type_code order by fetch_time_s,lbc_count) as pre_lbc,lead(lbc_count,1) over(partition by train_code,check_date,from_station_telecode,to_station_telecode,seat_type_code order by fetch_time_s,lbc_count) as next_lbc from syzndb.kp30_left_monitor_bak2019 where lbc_count>=0 and check_date =everyday) a
left join c
on a.check_date=c.check_date and a.seat_type_code=c.seat_type_code and a.train_code=c.train_code and a.from_station_telecode=c.from_station_telecode and a.to_station_telecode=c.to_station_telecode
where a.lbc_count=0 and a.pre_lbc>0 and a.next_lbc <5) b
where b.fetch_time_s>=b.fetch_max_time and b.fetch_time_s<=(b.check_date+ interval time_to_sec(b.from_station_time) minute)
group by b.train_code,b.check_date,b.from_station_telecode,b.to_station_telecode,b.seat_type_code) f
on f.check_date=c.check_date and f.seat_type_code=c.seat_type_code and f.train_code=c.train_code and f.from_station_telecode=c.from_station_telecode and f.to_station_telecode=c.to_station_telecode);
end
```



