
Questions from [jitbit](https://www.jitbit.com/news/181-jitbits-sql-interview-questions/)

```sql
drop table employee;
drop table department;
```
```sql
CREATE TABLE Employee(  
empId int not null,  
empName varchar(255) NOT NULL,
bossId int,
deptId int,
salary int
);  
```
```sql
CREATE TABLE Department(  
deptId int not null,  
deptName varchar(255) NOT NULL
);  
```
```sql
DELETE FROM DEPARTMENT;
insert into department values
(1,'ACME'),
(2,'3M'),
(3,'Google')
```
```sql
DELETE FROM employee;
insert into employee values
(1,'bob', null , 1, 50000),
(2,'alice',1,2,40000),
(4,'greg',1,2,60000),
(5,'dana',1,2,50000),
(6,'billy',1,3,60000),
(7,'candice',1,2,70000),
(8,'darin',1,1,60000),
(9,'emma',1,2,80000),
(10,'fran',1,1,90000)
```
Select employees (names) who have a bigger salary than their boss
-----
```sql
select e.empname from employee e
where e.salary > (
   select ee.salary 
   from employee ee 
   where ee.empID = e.BossID)
```

Select employees who have the biggest salary in their departments
-----
```sql
select e.deptid, e.salary, e.empname 
from employee e
where e.salary in (
   select max(salary) 
   from employee ee
   where ee.deptid = e.deptid
)
```

Select departments that have less than 3 people in it
-----
```sql

select e.deptid, count(*) 
from employee e
group by e.deptid 
having count(*) <3
```

Select employees that don't have a boss in the same department
-----
```sql
select e.empname from employee e where e.bossid = (
   select ee.empid 
   from employee ee 
   where e.bossid = ee.empid and e.deptid != ee.deptid
)
```
Select all departments along with the total salary there
-----
```sql
select sum(e.salary), d.deptname 
from employee e inner join department d 
	on e.deptid = d.deptid 
group by d.deptname
```

