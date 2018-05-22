Welcome to the CRUD-Operations-in-PostgreSQL wiki!

Install postgreSQL 9.5 create database and Follw UI and Command
Fllow command


**postgreSQL DATABASE :- **

CREATE  DATABASE demo 
   WITH  owner = postgres
        ENCODING = 'UTF8'
		TABLESPACE = PG_DEFAULT
		CONECATION LIMIT = -1;
	COMMENT ON DATABASE demo
	   IS 'Create sample database';

	   
CREATE TABLE weather (
    city            varchar(80),
    temp_lo         int,           -- low temperature
    temp_hi         int,           -- high temperature
    prcp            real,          -- precipitation
    date            date
);



-- CREATE TABLE cities;

  CREATE TABLE cities (
    name          varchar(80),
    location      point 
  );

  -- CREATE TABLE  STUDENT

  CREATE TABLE student ( 
      name       	varchar(40),
      email      	int,
      password   	int,      --only number allow 
      date       	date     -- Birthdate
  );

  
  -- DROP TABLE

  DROP TABLE student;




**SOME BASIC USE COMMANDS OF psql :-**

1 copyright 
2 help with SQL commands
3 help with psql commands
4 terminate with semicolon to execute quey 
5 quite command

\copyright 
\h [sql Command] 
\?[psql command]
\g [Execute query] Like create database demo \g

-----------USE NpgSql -------------------
After downloading it, you will find the Npgsql.dll file in the folder.
USE Step
Add the reference of the downloaded Npgsql.dll by right-clicking on the website in the Solution 
And then browse to the path (of the proceeding sub-steps) where Npgsql.dll was saved and then:

Click on the Browse tab.
Click on the Browse button.
Select the path of Npgsql.dll.
Click on the Add button.
Click on the OK button


And Now to do the CRUD operations using Npgsql.dll.



