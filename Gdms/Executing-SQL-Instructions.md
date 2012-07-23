It is very easy to execute an SQL instruction on a Gdms source. See the [Gdms SQL Reference](http://doc.orbisgis.org/en:4.0:sqllanguage:start) for the description of the supported grammar. 

# Getting the result of a query

```java
DataSourceFactory dsf = new DataSourceFactory();

// register a source
dsf.getSourceManager().register("myTable", new File("/home/toto/myFile.shp"));

// get a datasource from a query
DataSource ds = dsf.getDataSourceFromSQL(
    "SELECT * FROM myTable WHERE myField = 'value';");
```

By default the resulting source is read-only, as any other DataSource.

# Executing a query with no result

If a query does not return anything or has a result we are not interested in, it is even easier:

```java
DataSourceFactory dsf = new DataSourceFactory();

// register a source
dsf.getSourceManager().register("myTable", new File("/home/toto/myFile.shp"));

// execute a query
dsf.executeSQL("INSERT INTO myTable (myField) VALUES ('value2') ");
```
