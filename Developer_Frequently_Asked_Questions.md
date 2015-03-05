Developer Frequently Asked Questions

How to start db ?

How start rest api ?

Q: How to add records to a db tables ?

Keep the insert sqls in /recruitment-api/src/main/resources/data.sql. Spring boot will execute all the sql in data.sql file over the underlysing database during application startup.