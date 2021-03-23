* 窗口函数order by 最好是无重复数据列 重复数据列排序重复部分会随机排序  

* gbase没字段注释功能  

* *位置
  ```
  select *,substring(train_code,1,1) as train_ffromjnc_tqh;正确。
  Select substring(train_code,1,1) as train_f,* from jnc_tqh；异常
  ```

* 查看数据库执行信息
 `select * from information_schema.coordinators_task_information`

* 
