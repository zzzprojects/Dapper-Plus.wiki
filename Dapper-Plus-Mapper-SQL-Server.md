**_Library Under Construction (Available at the end of April)_**

Dapper **SqlServer** method allow to configure SqlServer options.

| Name               | Description |
| :----------------- | :-----------|
| SqlBulkCopyOptions | Sets the SqlBulkCopyOptions to use on insert if SqlBulkCopy is used to insert directly in the table. |

## SqlBulkCopyOptions
Sets the SqlBulkCopyOptions to use on insert if SqlBulkCopy is used to insert directly in the table.

### Example
Configure the entity order to use CheckConstraint, FireTrigger and TableLock. 
```csharp
var options = SqlBulkCopyOptions.CheckConstraints |
              SqlBulkCopyOptions.FireTriggers |
              SqlBulkCopyOptions.TableLock;

DapperPlusManager.Entity<Order>().SqlBulkCopyOptions(options);

connection.BulkInsert(orders);
```