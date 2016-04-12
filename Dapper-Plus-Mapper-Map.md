**_Library Under Construction (Available at the end of April)_**

Dapper Plus **Mapper** allow mapping the conceptual model (Entity) with the storage model (Database).

| Name     | Description |
| :------- | :---------- |
| Identity | Sets column which the database generates value. The value is outputted from the destination table in insert and merge action. |
| Ignore   | Sets one or many columns to ignore when using auto mapping. |
| Key      | Sets the key or composite key to use in an update, delete, and merge action. |
| Map      | Sets the columns list to input to the destination table. |
| Output   | Sets the columns list to output from the destination table in an insert, update, and merge action. |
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