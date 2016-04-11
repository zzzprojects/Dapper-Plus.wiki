**_Library Under Construction (Available at the end of April)_**

Dapper **Temporary Table** method allow to configure temporary table options.

| Name                          | Description |
| :---------------------------- | :-----------|
| TemporaryTableBatchByTable    | Sets the number of batch a temporary table can hold. |
| TemporaryTableInsertBatchSize | Sets the batch size for inserting in the temporary table. |
| TemporaryTableMinRecord       | Sets the minimum number of records for using the temporary table strategy. |
| TemporaryTableSchemaName      | Sets the temporary table schema name to use. |

## TemporaryTableBatchByTable
Sets the number of batch a temporary table can hold.

### Example
Configure the entity order to create a temporary table every 5 batchs.

```csharp
DapperPlusManager.Entity<Order>().TemporaryTableBatchByTable(5);

connection.BulkInsert(orders);
```

## TemporaryTableInsertBatchSize
Sets the batch size for inserting in the temporary table.

### Example
Configure the entity order to insert in the temporary table in batch of 50,000 entities.

```csharp
DapperPlusManager.Entity<Order>().TemporaryTableInsertBatchSize(50000);

connection.BulkInsert(orders);
```

## TemporaryTableMinRecord
Sets the minimum number of records for using the temporary table strategy.

### Example
Configure the entity order to use the temporary table only when insert 50 or more entities

```csharp
DapperPlusManager.Entity<Order>().TemporaryTableMinRecord(50);

connection.BulkInsert(orders);
```

## TemporaryTableSchemaName
Sets the temporary table schema name to use.

### Example
Configure the entity order to create the temporary table in the "zzz" schema.

```csharp
DapperPlusManager.Entity<Order>().TemporaryTableSchemaName("zzz");

connection.BulkInsert(orders);
```

## Provider Supported
- SQL Server
- SQL Azure