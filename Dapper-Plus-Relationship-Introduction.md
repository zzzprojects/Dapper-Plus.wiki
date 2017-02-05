In our example, you often see us chaining multiples action without specifying the relation parent/child:
```csharp
connection.BulkInsert(order, order => order.Invoice);

connection.BulkInsert(orderTransaction)
          .ThenBulkInsert(transaction => transaction.order);
```

There is two type of relation to handle
- Foreign Key Property
- Navigation Property

## Foreign Key Property
A foreign key property happen when the child entities have 

### Example
```csharp
public class Left
{
    public int ID { get; set; }
    public int IntColumn { get; set; }
    public List<Right> Rights { get; set; }
}

public class Right
{
    public int ID { get; set; }
    public int IntColumn { get; set; }
    // Foreign Key to Left Entity
    public int LeftID { get; set; }
}
```

### With AfterAction Event

#### Example
```csharp
// MAP
DapperPlusManager.Entity<Left>().Table("Left").InsertIfNotExists()
    .Identity(x => x.ID)
    .Ignore(x => x.Rights)
    .AfterAction((kind, left1) =>
    {
        if (kind == DapperPlusActionKind.Insert || kind == DapperPlusActionKind.Merge)
        {
            left1.Rights.ForEach(y => y.LeftID = left1.ID);
        }
    });

DapperPlusManager.Entity<Right>().Table("Right");

// Execute
connection.BulkInsert(lefts)
          .ThenBulkInsert(left => left.Rights);
```

### With ThenForEach Method
#### Example
```csharp
```