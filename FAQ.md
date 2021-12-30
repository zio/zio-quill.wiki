# Responses to various questions.

Over the years I've realized we need a place to compile repsonsa to various interesting questions and Gists are wholly insufficient for this. 
I will try to create a space for that here.

## How can I make a read-only connection.
This depends on your DB vendor and connection pool. If you are using Postgres with Hikari you should ideally only need to set this setting on the Hikari-layer but because of some configuration bugs you need to set it on the Datasource too. If you are using an `application.conf` add the following settings.
```
# Application.conf
testPostgresDB.readOnly=true
testPostgresDB.dataSource.readOnly=true
testPostgresDB.dataSource.readOnlyMode=always
```
Some relevant resources:
* [Postgres Driver properties](https://jdbc.postgresql.org/documentation/head/connect.html)
* [Hikari Connection issue](https://github.com/brettwooldridge/HikariCP/issues/1116)
* [Actual code of the hikari connection pool config](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-3.0.0/src/main/java/com/zaxxer/hikari/pool/PoolBase.java#L409)

