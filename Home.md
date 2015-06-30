Welcome to the SQL wiki!


select sum(salary_amount), department_number, job_code
from employee_sales.Employee
group by department_number,  job_code
where manager_employee_number in (1003, 1004, 1017)

select avg(budget_amount),  avg(budget_amount * 1.5) ,  department_number
from employee_sales.department
group by  department_number

select count(distinct manager_employee_number), count(distinct department_number) 
from employee_sales.Employee;

select department_name, min(salary_amount), max(salary_amount),  count(employee_number) as ce
from employee_sales.Employee e join  employee_sales.Department d
on e.department_number = d.department_number
group by 1
having ce > 5;

select employee_number, 
case 
when department_number=301 then (coalesce (salary_amount, job_code,0)  * 1.1)
when department_number  is NULL then (coalesce (salary_amount,  job_code,0)  * 0.95)
when department_number= 501 then (coalesce (salary_amount, job_code,0)  *1.2)
else coalesce (salary_amount,  job_code, 0)
end
from employee_sales.Employee;

select  department_number, sum(coalesce(salary_amount, 0)), avg(coalesce(salary_amount, 0)),  avg(nullifzero(salary_amount))
from employee_sales.Employee
group by department_number;

select department_name
from employee_sales.Department d, 
(select avg(budget_amount) as av 
from employee_sales.Department) as tabela
where d.budget_amount > tabela.av;


===============================================

 select d.department_name, last_name,d.budget_amount
,tabela.av,  e.salary_amount, sv.asl
from employee_sales.Department d  join employee_sales.Employee e
on d.department_number =  e.department_number
cross join
(select avg(budget_amount) as av 
from employee_sales.Department) as tabela
inner join
(select department_number as dn
,avg(salary_amount) as asl
from
employee_sales.employee
group by 1
) as sv 
on
e.department_number  = sv.dn
where d.budget_amount > tabela.av
and
e.salary_amount > sv.asl
;

create table department_copy as  employee_sales.Department with data
--as employee_sales.Employee with DATA  


 ================================================

update employee_copy
set salary_amount =  salary_amount * 1.1  
where department_number in  
(select department_number 
 from Department_copy
 where
 department_name like '%support%')
 
delete employee_copy  from employee_sales.Job j
where employee_copy.job_code = j.job_code
and   j.description like '%manager%'


===========================================



create view SumView as 
select sum(salary_amount) s,
			avg(salary_amount) a,
			min(salary_amount) minim,
			max(salary_amount) maxim			
from employee_copy
group by department_number;			


replace view SumView as
select department_number,
            sum(salary_amount) s,
			avg(salary_amount) a,
			min(salary_amount) minim,
			max(salary_amount) maxim			
from employee_copy
group by department_number;		

		
select last_name, salary_amount, s.a  from 	employee_copy e join SumView s
on e.department_number =  s.department_number
where e.salary_amount > s.a; 


=============================================


replace macro ex1a
(salary_min INTEGER default 0, salary_max INTEGER) as
(select last_name,
			 department_number,
			 salary_amount
 from  employee_sales.Employee
 where salary_amount > :salary_min 
				and  salary_amount < :salary_max;);
				
exec ex1a(50000, 100000)
exec ex1a (salary_max = 50000)	

create  macro ex2 as
(create table Dept_New as employee_sales.Department with  no data;);

exec ex2
show table Dept_New

create macro ex3 
(    dpt SMALLINT,
      dpt_name CHAR(30) CHARACTER SET LATIN NOT CASESPECIFIC ,
      bdg DECIMAL(10,2),
      men INTEGER) 
      as
       
(insert into Dept_New 
	  (department_number ,
      department_name,
      budget_amount ,
      manager_employee_number )
      values ( :dpt ,
      :dpt_name,
      :bdg, 
      :men );
      select * from Dept_New;);
      
replace macro ex4  
 (   department_number SMALLINT ,
      department_name CHAR(30) CHARACTER SET LATIN NOT CASESPECIFIC default 'Dept_New' ,
      budget_amount DECIMAL(10,2) default 0 ,
      manager_employee_number INTEGER default 0)
      as
      (exec ex3(:department_number ,,,
      					););
      					
      exec ex4(10,,,)					
	select * from Dept_New				
