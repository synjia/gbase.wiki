中位数
---
* 先分组排上序号，分组求出每组个数，再去对序号是 (floor((c.coun+1)/2),ceil((c.coun+1)/2)) 的求均值
```
create table jnc_odtraincode_upsum_new_t (
select d.*,e.med_tqh,e.avg_tqh from jnc_odtraincode_upsum_new d left join 
(select avg(c.first_tqh_n) as med_tqh,c.avg_tqh,c.from_station_telecode,c.to_station_telecode,c.check_date,c.seat_type_code from
(select a.*,b.coun,b.avg_tqh from 
(select *,row_number() over(partition by from_station_telecode,to_station_telecode,check_date,seat_type_code order by first_tqh_n) as row_ind from jnc_odtraincode_upsum_new where is_upsum=1  ) a 
left join ( select count(1) as coun,avg(first_tqh_n) as avg_tqh,from_station_telecode,to_station_telecode,check_date,seat_type_code from jnc_odtraincode_upsum_new where is_upsum=1 group by from_station_telecode,to_station_telecode,check_date,seat_type_code ) b 
on a.from_station_telecode=b.from_station_telecode and a.to_station_telecode=b.to_station_telecode and a.check_date=b.check_date and a.seat_type_code=b.seat_type_code) c
where c.row_ind in (floor((c.coun+1)/2),ceil((c.coun+1)/2)) 
group by c.avg_tqh,c.from_station_telecode,c.to_station_telecode,c.check_date,c.seat_type_code) e 
on d.from_station_telecode=e.from_station_telecode and d.to_station_telecode=e.to_station_telecode and d.check_date=e.check_date and d.seat_type_code=e.seat_type_code
);
```