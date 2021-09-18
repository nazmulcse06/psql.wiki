Welcome to the psql wiki!

INSERT INTO man(id, first_name, last_name, email, gender, date_of_birth, country_of_birth)
SELECT id, first_name, last_name, email, gender, date_of_birth, country_of_birth
FROM dblink('host=192.168.122.21 user=postgres password=postgres dbname=amigos', 'SELECT id, first_name, last_name, email, gender, date_of_birth, country_of_birth FROM person')
AS x(id BIGSERIAL, 
     first_name VARCHAR, 
     last_name VARCHAR, 
     email VARCHAR, 
     gender VARCHAR, 
     date_of_birth DATE, 
     country_of_birth VARCHAR)
     
     
     
     
     
     INSERT INTO man(first_name, last_name)
SELECT first_name, last_name
FROM dblink('host=192.168.122.21 port=5432 user=postgres password=postgres dbname=amigos', 
'SELECT first_name, last_name from person')
AS x(
     first_name VARCHAR, 
     last_name VARCHAR)
     
     
     
     
select nspname as schema
from pg_extension e
join pg_namespace n on n.oid = e.extnamespace
where extname = 'dblink'

CREATE EXTENSION dblink;

SELECT dblink_connect('myconn'
           ,'dbname=amigos port=5432 host=192.168.122.21 user=postgres password=postgres');
           
          
SELECT *
FROM   dblink('SELECT * FROM testtable'
        ) AS testtable (testtable_id integer, testtable_name text);
     
     
     
     
     
     
 select nspname as schema
from pg_extension e
join pg_namespace n on n.oid = e.extnamespace
where extname = 'dblink'



----------------docker-------------

INSERT INTO siem2.man(first_name, last_name, city)
SELECT first_name, last_name, 'nazmul'
FROM dblink('host=192.168.122.21 port=5432 user=postgres password=postgres dbname=amigos', 
'SELECT first_name, last_name from person')
AS x(
     first_name VARCHAR, 
     last_name VARCHAR)
     
truncate table siem2.man 
     
select nspname as schema
from pg_extension e
join pg_namespace n on n.oid = e.extnamespace
where extname = 'dblink'

SELECT dblink_connect('myconn'
           ,'dbname=amigos port=5432 host=192.168.122.21 user=postgres password=postgres');


Install:

https://github.com/httvhutceoscop/tutorials/blob/master/%5BPostgreSQL%5D%20Guide%20to%20install%20and%20use%20dblink%20in%20postgreSQL.md

https://dbeaver.io/download/



select first_name ,last_name, siem2.man.sid, siem2.sd_mapping.did from  siem2.man  
inner join siem2.sd_mapping on man.sid=sd_mapping.sid

select first_name ,last_name, siem2.man.sid, siem2.sd_mapping.did from  siem2.man  
inner join siem2.sd_mapping on man.sid=sd_mapping.sid


     
     
INSERT INTO siem2.man_1(first_name, last_name, city)
SELECT first_name, last_name, 'nazmul'
FROM dblink('host=192.168.122.21 port=5432 user=postgres password=postgres dbname=amigos', 
'SELECT first_name, last_name from person')
AS x(
     first_name VARCHAR, 
     last_name VARCHAR)
     



