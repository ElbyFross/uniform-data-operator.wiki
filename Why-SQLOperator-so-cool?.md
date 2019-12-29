Let's talk about work process that you'll face during the development of an app that will operate a data stored on a database server.

# Routine develompent process
1. Developing of a database model.
2. Creating a database on a SQL server based on the model.
3. Developing of classes/structures that will manage the database data.
4. Developing API for handle every possible queries for giving the app opportunity to manage database data.
### Optionally:
5. Something went wrong... we need a different columns and tables... Here we go again. 
6. *Come back to the first step and fix a problems on each next.* 
7. Spend hundreds hours on getting a good database and API because every change damage the base level of the process.
8. Congrats! You work is done. But I am bet, you hoping that you will never come back to the first step again.

# Devempment process with the UDO
1. Developing of a database model. 
> You no need to create the database on a server based on the model by yourself. The **UDO** will take care about later.
2. Creating markup table class. Define a properties and configuration by attributes.
> You no need to create an API for bridging the server and app for data exchange. A lot of common task can be covered by provided API and even not requires writing SQL queries manually.
3. Start the app. It will automatically connect to the server with defined configuration and create all the tables that still not created.

### Optionally:
If something went wrong an you should to change database model then you should drop the database and modifying the app's source code. 

The **UDO** will save a lot of time cause it simplify the steps.
* You haven't an SQL queries (onlu for uncommon tasks) so you no need to update them up to the relevant DB model.
* Updating of the source code that describe a table is very simple and fast. Depending from a required modification you or change an attributes (in case of columns params changed), or adding new members (if you need new columns or tables).
* Database deployment to the server is automatized. You no need to make an SQL queries manually. SQL handler generate all required queries by itself.

### Attention:
If the database already contains important data then **you should modify it manually**. An **SqlOperator** mustn't modify already created tables to prevent data corruption. It's to serious issue and the process must be controlled by an SQL engineer.