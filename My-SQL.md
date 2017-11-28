1. 创建demo的数据库：
create database 数据库名称 `create database demo;`
1. 进入数据库：`use demo;` #有很多数据库，所以要选择进入这个数据库
1. 显示目前所有的数据库：`show databases;`
1. 删除数据库demo：`drop database demo;`
1. 创建表：create table 表名（列名 类型……）`create table demo(id int, name varchar(100), age int, sex int`
#记住添加表格时，至少要加一列数据
1. 显示目前这个数据库下的所有表格：`show tables`

在MYSQL中要往表里插入数据，有两种方法：
1. 使用insert语句添加键入的数据
`insert into demo values(1,'nathan',19,1)`
1. 
