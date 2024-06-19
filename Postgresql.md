## Type Mapping
| postgresql                      | Kotlin                          |
|---------------------------------|---------------------------------|
| boolean                         | Boolean                         |
| "char"                          | Byte                            |
| smallint, int2, smallserial     | Short                           |
| int, int4, serial               | Int                             |
| bigint, int8, bigserial         | Long                            |
| real, float4                    | Float                           |
| double precision, float8        | Double                          |
| varchar(n), text, name, char(n) | String                          |
| bytea                           | ByteArray                       |
| void                            | Unit                            |
| interval                        | kotlinx.datetime.DateTimePeriod |
| money                           | PgMoney*                        |
| numeric                         | java.math.BigDecimal            |
| timestamp                       | kotlinx.datetime.Instant        |
| timestamptz                     | DateTime*                       |
| date                            | kotlinx.datetime.LocalDate      |
| time                            | kotlinx.datetime.LocalTime      |
| timetz                          | PgTimeTz*                       |
| uuid                            | kotlinx.uuid.UUID               |
| inet                            | PgInet*                         |
| json, jsonb                     | PgJson*                         |

\* types that are specific to the library

### Array Types
Array variants for all types are supported for 1 dimensional arrays and decode
to a `List<T>` for the desired type.

### Composite Types
Composite types are useful when trying to represent the contents of an entire
table row or for user defined types that are not existing tables. These are
supported but with a few conditions.

- data classes **ONLY**
- every field in the data class must be types that can be serialized into and
deserialized from the database
- the type must be registered with a connection to be used (once they are
registered, the type is available within all the adjacent pooled connections
for the lifetime of the pool which is generally the application life)

Take this composite definition:
```postgres-psql
CREATE TYPE my_type AS (
  id int,
  text_value text
);
```

That can be represented as a data class and registered with the connections.
```kotlin
data class MyType(val id: Int, val textValue: String)

val connection = Postgres.asyncConnection(connectOptions)
connection.registerCompositeType<MyType>("my_type")
```

Currently, this uses reflection to find the properties of the type when
registering and create new instances when deserializing. In the future we would
want to use a compiler plugin to generate and register these type globally. 

### Enum Types
Kotlin Enums can be used to represent custom enums in a postgresql database.
Take this enum definition:
```postgres-psql
CREATE TYPE my_enum AS ENUM ('First', 'Second', 'Third');
```

That can be represented as an enum class and registered with the connections.
```kotlin
enum class MyEnum {
  First,
  Second,
  Third,
}

val connection = Postgres.asyncConnection(connectOptions)
connection.registerEnumType<MyEnum>("my_enum")
```

This uses the `enumValues<E>()` to get the first match to the enum text value
exactly. It also writes the `Enum.name` exactly so make sure they match the
database value.

## Copy
Copy statements are supported for `COPY FROM` and `COPY TO`. There is also a custom
type, `CopyStatement` that is used in place of a hand created copy query. `CopyStatement`
provides all the features that a raw copy query provides but with some guardrails
to avoid issues (such as specifying the wrong value for options).

To interact with the copy API, there are methods on `PgAsyncConnection` and
`PgBlockingConnection` called:

- `copyIn`
- `copyOut`

```postgres-psql
CREATE TABLE test_table (
  id int,
  text_value text
) AS
SELECT 1, 'SQL data';
```
```kotlin
val rows = flowOf(
  "2,KDBC Docs\n".toByteArray(),
  "3,Extra Row\n".toByteArray(),
)
const val TABLE_NAME = "test_table"
const val SCHEMA_NAME = "public"
val copyInStatement = CopyStatement.TableFromCsv(
  tableName = TABLE_NAME,
  schemaname = SCHEMA_NAME,
)
val copyOutStatement = CopyStatement.TableToCsv(
  tableName = TABLE_NAME,
  schemaname = SCHEMA_NAME,
)

suspend fun main() {
  Postgres.connection(connectOptions).use { conn: PgConnection ->
    conn.copyIn(copyStatement, rows)
    /*
        This prints:
        1,SQL data
        2,KDBC Docs
        3,Extra Row
     */
    val queryResult: QueryResult = conn.copyOut(copyStatement)
    queryResult.rows.forEach { row: DataRow ->
      print("${row.id},${row.textValue}")
    }
    /*
        This prints:
        1,SQL data
        2,KDBC Docs
        3,Extra Row
     */
  }
}
```

Adding onto the `COPY FROM` raw data API, there is also the ability to provide data through an `InputStream`
(java), a `Source` (kotlinx-io), a `List<PgCsvCopyRow>`, and a `List<PgBinaryCopyRow>`. For `InputStream`
and `Source` the data is reading the bytes as passing them forward to the database. For `PgCsvCopyRow` and
`PgBinaryCopyRow`, the interfaces provide the ability to encode the data as either CSV rows or binary data
rows that are then passed the server.

Adding onto the `COPY TO` raw data API, there is also the ability to read the raw bytes into an
`OutputStream` (java), and a `Sink` (kotlinx-io).

## Listen/Notify
Postgresql databases support a `LISTEN/NOTIFY` protocol to subscribe to a
desired channel and publish asynchronous messages to subscribers. For both connection
types, messages are parsed as needed so the connection needs to flush the message
buffer to ensure all messages have been received before returning any pending messages
to the caller.
```kotlin
// Async
val asyncConnection = Postgres.asyncConnection(connectOptions)
// Receives all pending notifications
for (notification in asyncConnection.getNotifications()) {
    println(notification)
}

// Blocking
val blockingConnection = Postgres.blockingConnection(connectOptions)
// Receives all pending notifications
for (notification in blockingConnection.getNotifications()) {
    println(notification)
}
```

## PostGIS
PostGIS types are supported by calling the `includePostGisTypes` method on both
connection flavours. This adds PostGIS types to the pooled type registry so any
connection in the same pool will have the types available.

| postgresql | Kotlin        |
|------------|---------------|
| box        | PgBox         |
| circle     | PgCircle      |
| line       | PgLine        |
| lseg       | PgLineSegment |
| path       | PgPath        |
| point      | PgPoint       |
| polygon    | PgPolygon     |

All Kotlin types are found in this library

## Query Pipelining
A seldom referenced but powerful feature for postgres is to pipeline prepared
queries to reduce overall query time when executing multiple queries one after
another. Although the server receives and processes query requests
sequentially, all queries can be sent for processing and the results are pooled
into a single result to avoid continuous call and response messages from the
server between queries.

To execute queries pipelined, use the batch query API which utilizes query
pipelining for postgresql connections.

One big limitation to using pipelined queries is how the server treats each
query and the transactional nature of the querying. To avoid overly complex
client logic, the query pipeline API is an all or nothing machine. This means
that when executing the queries, either every query is a separate transactional
unit or all queries are grouped into a single transaction where 1 failure
causes all other queries to be aborted. However, this can be avoided when the
connection is already in an open transaction since the server does not
implicitly commit/rollback transaction when already in a transaction block.

<table>
  <thead>
    <tr><th>Regular</th><th>Pipelined</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <table>
            <tr>
                <td>Client</td>
                <td>Server</td>
            </tr>
            <tr>
                <td>send query 1</td>
                <td></td>
            </tr>
            <tr>
                <td></td>
                <td>process query 1</td>
            </tr>
            <tr>
                <td>receive rows 1</td>
                <td></td>
            </tr>
            <tr>
                <td>send query 2</td>
                <td></td>
            </tr>
            <tr>
                <td></td>
                <td>process query 2</td>
            </tr>
            <tr>
                <td>receive rows 2</td>
                <td></td>
            </tr>
            <tr>
                <td>send query 3</td>
                <td></td>
            </tr>
            <tr>
                <td></td>
                <td>process query 3</td>
            </tr>
            <tr>
                <td>receive rows 3</td>
                <td></td>
            </tr>
        </table>
      </td>
      <td>
        <table>
            <tr>
                <td>Client</td>
                <td>Server</td>
            </tr>
            <tr>
                <td>send query 1</td>
                <td></td>
            </tr>
            <tr>
                <td>send query 2</td>
                <td>process query 1</td>
            </tr>
            <tr>
                <td>send query 3</td>
                <td>process query 2</td>
            </tr>
            <tr>
                <td>receive rows 1</td>
                <td>process query 3</td>
            </tr>
            <tr>
                <td>receive rows 2</td>
                <td></td>
            </tr>
            <tr>
                <td>receive rows 3</td>
                <td></td>
            </tr>
        </table>
      </td>
    </tr>
  </tbody>
</table>