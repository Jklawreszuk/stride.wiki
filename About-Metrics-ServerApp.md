# SQL Database structure

![database](https://github.com/Jklawreszuk/stride/assets/31008367/a7c638c9-6ea9-4df3-b67b-878e726835b4)

## Undocumented entities

- **MetricCache** - This table should store result of SQL long processed queries in JSON. The server at certain intervals should also run special jobs that write the SQL result to a table, like `get-countries-job`. A big advantage is that the results are instantaneous, but this comes at the expense of data actuality. However, this table doesn't exists resulting that almost half of endpoints does not work.