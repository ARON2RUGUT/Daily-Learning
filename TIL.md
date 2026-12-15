# Date 9/12/2026
SQL Sub-Languages
Learnt about the first sub language of SQL which is DDl(Data Definition Language)
It is the subset of SQL that is used to define and change the structure of database tables.
DDL is concernered with tables, columns, constraints and indexes.
Also learnt about DDL commands!
1)CREATE command. This command defines a new table, its columns, data type and contraints
2) ALTER command. This command modifies an existing table's structure for example changes data types or even rename the table itself.
3) DROP command. This command on the side permanently removes a table and all its data and structure.
4)TRUNCATE command.This command removes all rows but still keeps the table structure that is the( columns, constraints, and indexes)
5) RENAME command. This command renames a table or column without touching data.

         We later went ahead and loked at DDL CREATE Command.
We did some labs using the create coomand 
Rules learnt when using the CREATE command while creating a database we use this command: CREATE DATABASE then followed by rhe database name. For example if I want to create reduzer school database i'll just type CREATE DATABASE Reduzer_school;
Another rule learnt is that evry command should end with a semicolon. We practised the create command under three popular RDBMSs that is the PostgreSQL,MySQL and SQlite.
Finnaly learnt about creating a table of a database using the DDL CCREATE command even though we did not dive so much into it becouse of time. We will continue from there tommorow.

## Date 14/12/2026
Learnt about DDL ALTER TABLE command. This command allows one to add, remove or change table columns without deleting or recreating the table. We went ahead and learnt about the add column aspect of ALTER DDL command. We learnt how this command is used in different RDBMSs that is the SQlite, MySQL and postgreSQL. This Command is used the same accross all the three RDBMSs.The command used is ALTER TABLE followed by the table name then the task to do and in this case ADD COLUMN then the column name to be added and finally the data type.For example if you want to add a phone_number column to an existing students table you run this command in the terminal. ALTER TABLE students then followed by ADD COLUMN phone_number and the datatyope which is text.When you repeat all this command on MySQL, SQlite and postgreSQL they all do the same.
ALTER command is also used to rename a column For examlpe if you want to change an existing column in students table by tha name age to student you just execute this commands no mater what kind of RDBMSs you are using ALTER TABLE student RENAME COLUMN age TO student_ageALTER command can also be used in cases where you want to rename an entire table. We did an example where e changed students table to university_students.We used the following commands across the three RDBMSs.ALTER TABLE students RENAME TO university_students;
Finally, we learnt that the ALTER command can also be used to change a columns data type. We learnt that this SQLite does not support ALTER COLUMN Acommand for changing a collumn data type.We did some labs with MySQL and PostgreSQL. We also learnt that also the commands in this two RDBMSs also differ. In MySQL, we used the following commands ALTER TABLE student MODIFY COLUMN age INT;. In PostgreSQL, We used the following command ALTER TABLE students ALTER COLUMN age  TYPE INTEGER;

## DATE 15/12/2026
Today we went ahead and learnt about the other sub language of SQL which is DML 
DML in full stands for Data Manipulation Language. This command deals with actual datastored inside the database tables. Inshort this language uses commands that are used to cahngerecords in tables. We empasized the difference between DDL nad DML and we found out that DDL deals with the structure of the database and DML deals with the records stored inside those tables. A good example is that creating a students table we used DDL while adding a new student in that tanle we use DML. Also the student email if it is there we use DML. 
We learnt about three main comands used in DML.This commands include the folowing. 1)INSERT, 2)UPDATE and 3)DELETE. We did some practicle examples with INSERT and UPDATE commands
  1) INSERT command. This command is mainly used for adding new records in an existing table.A good exmple that we used we imagined that we had a table called students with the following columns, studen_id, first_name, last_name age and email. Those columns has records by such as 1 john kamau 22 john@gmail.com. We registered a new student . We used the following syntax INSERT INTO followed ny the table_name,( column, column2, column30 values value1, value2, value3. We used an examle of adding a student record by tha name peter mwangi.INSERT INTO students(student_id, first_name, laste_name, age, email) VALUES in those columns (2, Peter, Mwangi,  23, peter@gmail.com.

We went ahead and lernt about the second comamds of DML which is UPDATE command. This command is used to modify existing record records in a database table. I have not understood this UPDATE command properly so I'LL have to go through it again so yhat i can write a good report
