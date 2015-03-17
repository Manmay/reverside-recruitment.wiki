Developer Frequently Asked Questions

**Q: How to start database ?**

In-memory database HSQL automatically starts during application startup. 

**Q: How start rest service ?**

Execute gradle task [gradle bootRun] from reverside-api project to start rest services.

**Q: How to create database tables ?**

Prepare ddl to create table and append them to /recruitment-api/src/main/resources/schema.sql. Spring boot will execute all the ddls in schema.sql file over the underlying database during application startup.

**Q: How to insert data to a database tables ?**

Prepare insert sqls and append them to /recruitment-api/src/main/resources/data.sql. Spring boot will execute all the sql in data.sql file over the underlying database during application startup.

Q: How to make a service secured ?

If the service url matches the pattern /api/** then the service is secured with HTTP basic auth.