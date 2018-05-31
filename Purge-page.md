# Dbutils
Is a project that uses rich [metadata](https://docs.oracle.com/javase/7/docs/api/java/sql/DatabaseMetaData.html)to pull database information. 

`conn.getMetaData()
    .getTables(null, sFrmSchema, sTablename, new String[]{"TABLE", "AL_IAS"}); `
to pull all tables information 

