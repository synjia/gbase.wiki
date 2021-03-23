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
* lag() 滞后
```
```

* lead() 领先
```
```