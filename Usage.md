## Basic Usage
### Query API
Usage with the high level Query API
```kotlin
suspend fun main() {
  val connectOptions = PgConnectOptions(
    host = "localhost",
    port = 5342U,
    username = "username",
    password = "yourSecretPassword",
    applicationName = "MyFirstKdbcProject"
  )
  val connection = Postgres.asyncConnection(connectOption = connectOptions)
  val text: String = connection.createQuery("SELECT 'KDBC Docs'").fetchScalar()
  println(text) // KDBC Docs
  connection.close()
}
```

Like most database drivers, it is recommended to always close connections as
soon as you are done with them. This can be done with a call to
`AsyncConnection.close()` but like with `AutoCloseable` objects in Kotlin, there is
an extension method `AsyncConnection.use` which will always close a connection when
the scope of the method ends (including non-local returns).
```kotlin
suspend fun main() {
  val connectOptions = PgConnectOptions(
    host = "localhost",
    port = 5342U,
    username = "username",
    password = "yourSecretPassword",
    applicationName = "MyFirstKdbcProject"
  )
  // The connection is provided as an argument to the inlined lambda and the connection is always
  // closed before exiting the block 
  Postgres.asyncConnection(connectOption = connectOptions).use { conn: PgConnection ->
    val text: String = conn.createQuery("SELECT 'KDBC Docs'").fetchScalar()
    println(text) // KDBC Docs
  }
}
```

Using the Query API you can bind parameters to the statement to send data to
the server with the query.
```kotlin
suspend fun main() {
  val connectOptions = PgConnectOptions(
    host = "localhost",
    port = 5342U,
    username = "username",
    password = "yourSecretPassword",
    applicationName = "MyFirstKdbcProject"
  )
  // The connection is provided as an argument to the inlined lambda and the connection is always
  // closed before exiting the block
  Postgres.asyncConnection(connectOption = connectOptions).use { conn: PgConnection ->
    conn.createPreparedQuery("CALL your_stored_procedure($1, $2)")
        .bind(1)
        .bind("KDBC Docs")
        .execute()
  }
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

suspend fun main() {
  // The connection is provided as an argument to the inlined lambda and the connection is always
  // closed before exiting the block
  Postgres.asyncConnection(connectOption = connectOptions).use { conn: PgConnection ->
    val rows = conn.createQuery("SELECT 1 id, 'KDBC Docs' string_value").fetchAll(TableRowParser)
    println(rows.joinToString(prefix = "[", postfix = "]")) // [TableRow(id=1,text=KDBC Docs)]
  }
}
```

The last feature of the query API is the prepared query batching. This allows database clients
to use custom features to improve query performance for executing multiple queries are the
same query multiple times with different parameters. In any case, the batch is created using
the `AsyncConnection/BlockingConnection.createPreparedQueryBatch()` which returns a query batch
object. With this object you can add more prepared queries and then add parameters to those queries.

```kotlin
val connectOptions = PgConnectOptions(
  host = "localhost",
  port = 5342U,
  username = "username",
  password = "yourSecretPassword",
  applicationName = "MyFirstKdbcProject"
)
const val query1 = "INSERT INTO temp_table(field_1,field2) VALUES ($1,$2)"
const val query2 = "INSERT INTO other_table(field_1) VALUES ($1)"

suspend fun main() {
  Postgres.asyncConnection(connectOption = connectOptions).use { conn: PgConnection ->
    val batch = conn.createPreparedQueryBatch()
    batch.addPreparedQuery(query1)
      .bind(1)
      .bind(2)
    batch.addPreparedQuery(query1)
      .bind(3)
      .bind(4)
    batch.addPreparedQuery(query2)
      .bind(5)
    batch.executeQueries(query2)
  }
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
SSL support has been added for async connections as of `V0.0.3`. The option will be selected automatically if you use default connection settings and the database server accepts/requires SSL connections. Blocking connections would be more platform specific and I'm not even sure I will keep the blocking part of the library.