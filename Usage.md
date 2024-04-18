## Basic Usage
### Query API
Usage with the high level Query API
```kotlin
val connectOptions = PgConnectOptions(
      host = "localhost",
      port = 5342U,
      username = "username",
      password = "yourSecretPassword",
      applicationName = "MyFirstKdbcProject"
)
val connection = Postgres.connection(connectOption = connectOptions)
val text: String = connection.query("SELECT 'KDBC Docs'").fetchScalar()
println(text) // KDBC Docs
connection.close()
```

Like most database drivers, it is recommended to always close connections as
soon as you are done with them. This can be done with a call to
`Connection.close()` but like with `AutoCloseable` objects in Kotlin, there is
an extension method `Connection.use` which will always close a connection when
the scope of the method ends (including non-local returns).
```kotlin
val connectOptions = PgConnectOptions(
      host = "localhost",
      port = 5342U,
      username = "username",
      password = "yourSecretPassword",
      applicationName = "MyFirstKdbcProject"
)
// The connection is provided as an argument to the inlined lambda and the connection is always
// closed before exiting the block 
Postgres.connection(connectOption = connectOptions).use { conn: PgConnection ->
    val text: String = conn.query("SELECT 'KDBC Docs'").fetchScalar()
    println(text) // KDBC Docs
}
```

Using the Query API you can bind parameters to the statement to send data to
the server with the query.
```kotlin
val connectOptions = PgConnectOptions(
      host = "localhost",
      port = 5342U,
      username = "username",
      password = "yourSecretPassword",
      applicationName = "MyFirstKdbcProject"
)
// The connection is provided as an argument to the inlined lambda and the connection is always
// closed before exiting the block
Postgres.connection(connectOption = connectOptions).use { conn: PgConnection ->
    conn.query("CALL your_stored_procedure($1, $2)")
        .bind(1)
        .bind("KDBC Docs")
        .execute()
}
```

The Query API also provides the ability to parse rows directly using a
`RowParser<T>` which defines a method to convert a `DataRow` into the required
type `T`. The hope is to make this into a compiler plugin so `RowParser<T>`
implementations are auto generated in the future. Either that or we hook into
the kotlinx Serialization library to get compiler support.
```kotlin
data class TableRow(val id: Int, val text: String)

object TableRowParser : RowParser<TableRow> {
    override fun fromRow(row: DataRow): Row {
        return TableRow(
          id = row.getInt(0)!!,
          text = getStringOrThrow(row, "string_value")
        )
    }
}

val connectOptions = PgConnectOptions(
  host = "localhost",
  port = 5342U,
  username = "username",
  password = "yourSecretPassword",
  applicationName = "MyFirstKdbcProject"
)
// The connection is provided as an argument to the inlined lambda and the connection is always
// closed before exiting the block
Postgres.connection(connectOption = connectOptions).use { conn: PgConnection ->
    val rows = conn.query("SELECT 1 id, 'KDBC Docs' string_value").fetchAll(TableRowParser)
    println(rows.joinToString(prefix = "[", postfix = "]")) // [TableRow(id=1,text=KDBC Docs)]
}
```

### Connection Pooling
By default, connections are pooled based upon unique connect options provided
to the database vendor's specific `Connection.connect()` methods. This means
that you don't need to worry about making `javax.sql.DataSource` instances and
using them. However, you do need to configure pooling options in the connect
options if you want to override the various database connection specific
default behaviour. In our opinion, the trade-offs are worth it because it means
you get to reuse physical TCP connections by default, so you might only need to
create 1 connection during the lifecycle of your application and never have to
create another one again.

### Low level API
Usage with the low level API that uses `StatementResult` which is a collection
of `QueryResult`s that contains rows as a `ResultSet`. Each of these types are
iterable allowing you to use hook into the extension methods the Kotlin stdlib
provides.
```kotlin
val connectOptions = PgConnectOptions(
    host = "localhost",
    port = 5342U,
    username = "username",
    password = "yourSecretPassword",
    applicationName = "MyFirstKdbcProject"
)
val connection = Postgres.connection(connectOption = connectOptions)
val statementResult = connection.sendQuery("SELECT 'KDBC Docs'")
val queryResult = statementResult[0]
println(queryResult.rowAffected) // 1
println(queryResult.rows.columnCount) // 1
val rows = queryResult.toList()
println(rows.size) // 1
println(rows[0].getString(0)) // KDBC Docs
```

### Blocking Connections
Although the main focus of this library is to let Kotlin shine with suspending
functions, there is also a `BlockingConnection`, `BlockingQuery` and
`BlockingQueryBatch` flavours for those that don't need function suspending
(e.g. CLI applications that do not utilize multi-threading). These
implementations closely resemble their suspending comrades but with
non-suspending functions and blocking collection types (i.e. `Sequence` over
`Flow`). Most of the codebase does not directly depend upon suspension, such as
encoding and decoding values, so most of the code can be shared.

### SSL
Unfortunately, I have yet to fully understand how to implement SSL using Ktor
or Java sockets, but we have that as a feature that is needed before this
library can be used more broadly.