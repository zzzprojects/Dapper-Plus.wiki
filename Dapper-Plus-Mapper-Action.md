# Documentation moved [here](http://dapper-plus.net/action-options)

## InsertIfNotExists
Insert entities only no entities with the same key already exists in the destination.

### Example

```csharp
DapperPlusManager.Entity<Order>()
                 .InsertIfNotExists();

connection.BulkInsert(orders);
```