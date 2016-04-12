**_Library Under Construction (Available at the end of April)_**

Dapper Plus Mapper allow to map the conceptual model (Entity) with the storage model (Database) and configure options to perform Bulk Actions.

- [Map](https://github.com/zzzprojects/Dapper-Plus/wiki/dapper-plus-mapper-map)
   - Identity
   - Ignore
   - Key
   - Map
   - Output
   - Table
- [Batch Options](https://github.com/zzzprojects/Dapper-Plus/wiki/dapper-plus-mapper-batch)
   - Batch Delay Interval
   - Batch Size
   - Batch Timeout
- [SQL Server Options](https://github.com/zzzprojects/Dapper-Plus/wiki/dapper-plus-mapper-sql-server)
   - SqlBulkCopyOptions
- [Temporary Table Options](https://github.com/zzzprojects/Dapper-Plus/wiki/dapper-plus-mapper-temporary-table)
   - Temporary Table Batch by Table
   - Temporary Table Insert Batch Size
   - Temporary Table Min Record
   - Temporary Table Schema Name
- [Transient Error Options](https://github.com/zzzprojects/Dapper-Plus/wiki/dapper-plus-mapper-transient-error)
   - Retry Count
   - Retry Interval

```csharp
DapperPlusManager.Entity<Order>().Table("Orders")
                                 .Identity(x => x.ID)
                                 .BatchSize(200);
```