type
---
* decimal转整数
  `Cast (列名 as signed) as 别名`

***

string
---
* `substring(参数1，参数2，参数3)`，其中三个参数分别表示：参数1表示需要截取的字符串，参数2表示从字符串的那个位置开始截取（字符串下标从1开始），参数3表示要截取多少位，如果不写，表示截取从参数2指定的位置开始剩下的全部字符.  

* `left(列名，长度)` 某列字符串从左开始截取某长度

***

date
---
* datetime类型转date类型：DATE（）
 `DATE(a.check_date)=to_date(b.train_date,'YYYYMMDD')`

* datetime ,date,time 
  ` SELECT NOW(),CURDATE(),CURTIME()`  
  `NOW(), DATE(NOW()), TIME (NOW()), CONCAT(DATE(NOW()), ' ', TIME (NOW())) `  
  ```
  -- str 转 datetime date time
  str_to_date('2019-04-25 08:50:00', '%Y-%m-%d %H:%i:%s'),DATE('2019-04-25 08:50:00'),TIME ('2019-04-25 08:50:00'),
  Select str_to_date('20200101','%Y%m%d%H:%i:%s');
  Select str_to_date('202001012020','%Y%m%d%H%i:%s')
  str_to_date('2019-04-25 08:50:00', '%Y-%m-%d %T'),

  -- 比较
  NOW() = CONCAT(DATE(NOW()), ' ', TIME (NOW())),
  DATE(NOW()) = '2019-04-25',
  NOW() = DATE(NOW()),
  NOW() = TIME (NOW());
  ```

* date->str
 ```
 DATE_FORMAT(check_date,'%Y%m%d')；
 ```

* 计算date，datetime差值（有null返回null）;Time_to_sec只转换时分秒部分不转换日部分
  ```
  Select TIMESTAMPDIFF(second,str_to_date('20200101202030','%Y%m%d%H%i%s'),str_to_date('20200102202029','%Y%m%d%H%i%s'))
  Select time_to_sec('0635')*60 时分字符串转秒*60即真实秒 再check_date+interval 3 hour 实现日期加时分
  (check_date+interval(3+cast(substring(from_station_time,1,2)as int)) hour)
  或者 select str_to_date('2019-06-1410:00:00','%Y-%m-%d%H:%i:%s')+interval time_to_sec('0653') minute;
  ```
* 获取年月日
  `select id, phone,time,year(time),month(time), DAY(time),TIME(time) from user where phone='xxxxxx'  #分别取年、月、日、时间`