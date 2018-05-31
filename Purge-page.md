# Dbutils
Is a nice project that uses [jdbc metadata!!](https://docs.oracle.com/javase/7/docs/api/java/sql/DatabaseMetaData.html) to pull database information. This includes tables, columns, indexes, foreign keys. The thought process behind this project was to copy a database structure over to another database engine for example from oracle database copy the tablke structure over to MySQL, Postgres and so on. There is another spin off project to copy data from source to destination database which could be same as source / a different database engine 

``conn.getMetaData()
    .getTables(null, sFrmSchema, sTablename, new String[]{"TABLE", "AL_IAS"}); ``
to pull all tables information 
then for each table 
### calls getMetaData.[get columns](https://docs.oracle.com/javase/7/docs/api/java/sql/DatabaseMetaData.html#getColumns(java.lang.String,%20java.lang.String,%20java.lang.String,%20java.lang.String))
