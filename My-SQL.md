1. 创建demo的数据库：
create database 数据库名称 `create database demo;`
1. 进入数据库：`use demo;` #有很多数据库，所以要选择进入这个数据库
1. 显示目前所有的数据库：`show databases;`
1. 删除数据库demo：`drop database demo;`
1. 创建表：create table 表名（列名 类型……）`create table demo(id int, name varchar(100), age int, sex int`
#记住添加表格时，至少要加一列数据
1. 显示目前这个数据库下的所有表格：`show tables`
1. 删除表格：drop table 表名 `drop table demo;`
1. 查看表结构：desc 表名 #会显示表里的字段名、数据类型、约束条件等 `desc demo`

alter table 语句，用于在已有的表中添加、修改或删除列，更新表名、字段类型等
1. 增加一列：ALTER TABLE 表名 ADD 列名 新列数据类型
`alter table demo add birthday date`
1. 删除一列：ALTER TABLE 表名 DROP 列名
`alter table demo drop birthday`
1. 修改字段名：ALTER TABLE 表名 CHANGE 旧字段名 新字段名 类型；
`alter table demo change name englishname varchar(100)`
1. 修改表名：ALTER TABLE 旧表名 RENAME 新表名；
`alter table demo rename demo1`

在MYSQL中要往表里插入数据，有两种方法：
1. 使用insert语句添加键入的数据，这种是手动添加数据
`insert into demo values(1,'nathan',19,1)` #没有使用列名
`insert into demo (id,name,age,sex) values(8,'mike',18,1)`#使用列名
`insert into demo (id,age,sex,name) values (9,20,1,'kevin')` #列的顺序与原表不一致
`insert into demo (id,age,sex) values(10,21,1)`#插入部分数据，没有插入的数据系统自动补空NULL
#注意字符要加单引号；插入的数据要符合数据类型
1. 从外部导入数据：loda data   into demo

SELECT语句
1. 查询指定要显示的字段；如果是要查看所有的列，则用*表示；
SELECT 列名 FROM 表名
1. WHERE 限制条件—— 指定查询条件，起到过滤的作用，例如：大于，小于等 `select name from demo where age>19` #查看表中年龄大于19岁的人的姓名
1. GROUP BY 列名——按指定列名进行分组统计，记住它一定是跟着集合函数一起使用，以下是几种集合函数：
* max() 统计最大值 `select max(age) from demo`#表里年龄最大的学生年龄是多少？
* min() 统计最小值 `select min(age) from demo`
* count() 计数，如果需要去计算列进行去重，则count(distinct) #比如计算今天有多少会员购买，要把其中买了多次的会员订单进行去重
`select count(age) from demo`
* avg() 计算平均数 `select avg(age) from demo`
* sum() 汇总 `select sum(age) from demo`
`select name, sum(age) as sum_age from demo` # 把相同姓名的年龄汇总，然后后面增加一列sum_age显示结果
1. HAVING 列名——对分组统计后的结果进行限制
1. ORDER BY 列名——对查询结果进行排序（ASC升序，DESC降序），默认是升序 `select * from demo order by age desc` #根据年龄降序排序
1. LIMIT N——给出N条数据 `select * from demo limit 5`  #限制只看表的前面5行
1. DISTINCT——去除重复 `select distinct name from demo where age>19` #他就会把重复的姓名给删了


