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
Learnt about DDL ALTER TABLE command. This command allows one to add, remove or change table columns without deleting or recreating the table. We went ahead and learnt about the add column aspect of ALTER DDL command. We learnt how this command is used in different RDBMSs that is the SQlite, MySQL and postgreSQL. This Command is used the same accross all the three RDBMSs.The command used is ALTER TABLE followed by the table name then the task to do and in this case ADD COLUMN then the column name to be added and finally the data type. 
