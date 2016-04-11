**_Library Under Construction (Available at the end of April)_**

Dapper **Map** method allow to configure map options.

| Name   | Description |
| :----- | :-----------|
| Column | Sets the columns to input to the destination tables. |
| Key    | Sets the key to use with the destination tables for update, delete and merge operations. |
| Output | Sets the columns to output from the destination tables. |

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