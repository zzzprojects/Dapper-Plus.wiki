In our example, you often see us chaining multiples action without specifying the relation parent/child:
```csharp
connection.BulkInsert(lefts, left => left.Rights);

connection.BulkInsert(lefts)
          .ThenBulkInsert(left => left.Rights);
```

There is two type of relation to handle
- Foreign Key Property
- Navigation Property

## Foreign Key Property
A foreign key property happen when the child entities have .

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
    .AfterAction((kind, x) =>
    {
        if (kind == DapperPlusActionKind.Insert || kind == DapperPlusActionKind.Merge)
        {
            x.Rights.ForEach(y => y.LeftID = x.ID);
        }
    });

DapperPlusManager.Entity<Right>().Table("Right");

// EXECUTE
connection.BulkInsert(lefts)
          .ThenBulkInsert(left => left.Rights);
```

### With ThenForEach Method
#### Example
```csharp
// MAP
DapperPlusManager.Entity<Left>().Table("Left").InsertIfNotExists()
    .Identity(x => x.ID)
    .Ignore(x => x.Rights);

DapperPlusManager.Entity<Right>().Table("Right");

// EXECUTE
connection.BulkInsert(lefts)
          .ThenForEach(x => x.Rights.ForEach(y => y.LeftID = x.ID))
          .ThenBulkInsert(x => x.Rights);
```

## Navigation Property
A navigation property happen when the child have a reference to the parent.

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

    // Navigation Property
    public Left Left { get; set; }
}
```

### With AfterAction Event

#### Example
```csharp
// MAP
DapperPlusManager.Entity<Left>().Table("Left").InsertIfNotExists()
    .Identity(x => x.ID)
    .Ignore(x => x.Rights)
    .AfterAction((kind, x) =>
    {
        if (kind == DapperPlusActionKind.Insert || kind == DapperPlusActionKind.Merge)
        {
            x.Rights.ForEach(y => y.Left = x);
        }
    });

DapperPlusManager.Entity<Right>().Table("Right")
    .Map(x => new
    {
        x.ID,
        LeftID = x.Left.ID,
        x.IntColumn
    });

// EXECUTE
connection.BulkInsert(lefts)
          .ThenBulkInsert(left => left.Rights);
```

### With ThenForEach Method
#### Example
```csharp
// MAP
DapperPlusManager.Entity<Left>().Table("Left").InsertIfNotExists()
    .Identity(x => x.ID)
    .Ignore(x => x.Rights);

DapperPlusManager.Entity<Right>().Table("Right")
    .Map(x => new
    {
        x.ID,
        LeftID = x.Left.ID,
        x.IntColumn
    });

// EXECUTE
connection.BulkInsert(lefts)
          .ThenForEach(x => x.Rights.ForEach(y => y.Left = x))
          .ThenBulkInsert(x => x.Rights);
```