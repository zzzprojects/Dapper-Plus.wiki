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
```

### With ThenForEach Method
#### Example
```csharp
```