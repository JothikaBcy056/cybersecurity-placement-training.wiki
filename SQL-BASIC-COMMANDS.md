SQL BASIC COMMANDS:

Step 1: Go to MySQL Workbench and type in query.

Step 2: create database rain; or any name that you want to create.

Step 3: Type show databases; which will show the data.

Step 4: Type use rain;

Step 5: Type create table detail(                     (creating a table with the name that you want)
             id int primary key auto_increment,
             email varchar(255) not null unique,
             bio text,
             country varchar(255))

Step 6: Type insert into detail                    (inserting values to detail)
             (email,bio,country) values(
             'jothijoo2207@gmail.com',
             'i love stranger!',
             'India'
             );

Step 7: Again insert the values to detail how many rows you want.

Step 8: Type select * from detail;       (for selecting details which is present)

Step 9: select id,email from detail      (for selecting only id and email in the table)

Step 10: select id,email from detail order by id asc;      (arranging in ascending order)

Step 11: select id,email from detail order by id desc;     (arranging in descending order)

Step 12: select id,email from detail where country='Singapore';     (selecting id and email which present in the country name singapore)

Step 12: select id,email from detail where id>1;          (displaying id which is greater than 1)

Step 13: select id,email from detail where id<=4;          (displaying id upto number 4)

Step 14: select id,email from detail where country='Singapore' and email like 'd%' ;      (displaying email with the letter d and with country singapore)

 