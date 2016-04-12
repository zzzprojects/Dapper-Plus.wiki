**_Library Under Construction (Available at the end of April)_**

Dapper Plus **Mapper** allow mapping the conceptual model (Entity) with the storage model (Database).

| Name     | Description |
| :------- | :---------- |
| Identity | Sets column(s) which the database generates value. The value is outputted from the destination table (insert and merge action). |
| Ignore   | Sets column(s) to ignore. |
| Key      | Sets column(s) to use for Primary Key (update, delete, and merge action). |
| Map      | Sets column(s) to input to the destination table. |
| Output   | Sets column(s) to output from the destination table (insert, update, and merge action). |
| Table    | Sets the destination table or view name (including schema). |

## Dapper Plus - Mapper - Identity
Sets column(s) which the database generates value. The value is outputted from the destination table (insert and merge action).

### Example
Identity column
```csharp
DapperPlusManager.Entity<Order>()
                 .Identity(x => x.OrderID);
```

## Dapper Plus - Mapper - Ignore
Sets column(s) to ignore.

### Example
Ignore single column
```csharp
DapperPlusManager.Entity<Order>()
                 .Ignore(x => x.Column1);
```

Ignore many columns
```csharp

DapperPlusManager.Entity<Order>()
                 .Ignore(x => new { x.Column1, x.Column2, x.Column3 });
```

## Dapper Plus - Mapper - Key
Sets column(s) to use for Primary Key (update, delete, and merge action).

### Example
Single Key
```csharp
DapperPlusManager.Entity<Order>()
                 .Key(order => order.OrderID);
```

Composite Key
```csharp
DapperPlusManager.Entity<Order>()
                 .Key(order => new { order.ApplicationID, order.OrderCode });
```

## Dapper Plus - Mapper - Map
Sets column(s) to input to the destination table.

### Example
Map with an anonymous type. Sets the property name only if different from the database.

```csharp
DapperPlusManager.Entity<Order>()
                 .Map(order => new { qty = order.TotalQuantity, order.TotalPrice });
```

Map with hardcoded string
```csharp
DapperPlusManager.Entity<Order>()
                 .Map(order => order.TotalQuantity, "qty")
				 .Map(order => order.TotalPrice, "TotalPrice");
```

Map with constant value
```csharp
DapperPlusManager.Entity<Order>()
                 .Map(order => new { ConstantColumn1 = 1)
				 .Map(order => 2, "ConstantColumn2");
```

Map with formula
```csharp
DapperPlusManager.Entity<Order>()
                 .Map(order => new { AvgPrice1 = order.TotalPrice/order.TotalQuantity })
                 .Map(order => order.TotalPrice / order.TotalQuantity, "AvgPrice2");
```

```csharp
DapperPlusManager.Entity<Order>()
                 .Map(order => order.TotalQuantity, "qty")
				 .Map(order => order.TotalPrice, "TotalPrice");
```

## Dapper Plus - Mapper - Output
Sets column(s) to output from the destination table (insert, update, and merge action).

### Example
Output single column
```csharp
DapperPlusManager.Entity<Order>()
                 .Output(order => order.Column1);
```

Output many columns
```csharp
DapperPlusManager.Entity<Order>()
                 .Output(order => new { order.Column1, order.Column2, order.Column3 });
```

## Dapper Plus - Mapper - Table
Sets the destination table or view name (including schema).

### Example
By default, the name mapped is singular.
```csharp
DapperPlusManager.Entity<Order>()
                 .Table("zzz.customers");
```