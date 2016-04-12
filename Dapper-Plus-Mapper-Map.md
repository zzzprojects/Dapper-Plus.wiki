**_Library Under Construction (Available at the end of April)_**

Dapper Plus **Mapper** allow mapping the conceptual model (Entity) with the storage model (Database).

| Name     | Description |
| :------- | :---------- |
| Identity | Sets column(s) which the database generates value. The value is outputted from the destination table (insert and merge action). |
| Ignore   | Sets column(s) to ignore when using auto mapping. |
| Key      | Sets column(s) to use for Primary Key (update, delete, and merge action) |
| Map      | Sets column(s) to input to the destination table. |
| Output   | Sets column(s) to output from the destination table (insert, update, and merge action). |
| Table    | Sets the destination table name (including schema). |

## Dapper Column
Sets the columns to input to the destination tables.

### Example
Configure the entity order to input the total price and total quantity property

```csharp
DapperPlusManager.Entity<Order>().Column(order => new { order.TotalPrice, 
                                                        order.TotalQuantity });

connection.BulkInsert(orders);
```

## Dapper Key
Sets the key to use with the destination tables for update, delete and merge operations.

### Example
Configure the entity order to use the OrderID as key

```csharp
DapperPlusManager.Entity<Order>().Key(order => order.OrderID);

connection.BulkInsert(orders);
```

## Dapper Output
Sets the columns to output from the destination tables.

### Example
Configure the entity order to output the OrderID...

```csharp
DapperPlusManager.Entity<Order>().Output TBD

connection.BulkInsert(orders);
```