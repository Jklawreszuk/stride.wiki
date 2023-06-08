# SQL Database structure

![database](https://github.com/Jklawreszuk/stride/assets/31008367/a7c638c9-6ea9-4df3-b67b-878e726835b4)

## Undocumented entities

- **MetricCache** - This table should store result of SQL long processed queries in JSON (most sql queries couldn't be converted to indexed views). The server at certain intervals should also run special jobs that write the SQL result to a table, like `get-countries-job`. The big advantage is that the results are instant, but this comes at the expense of data validity.. However, this table doesn't exists resulting that almost half of endpoints does not work.