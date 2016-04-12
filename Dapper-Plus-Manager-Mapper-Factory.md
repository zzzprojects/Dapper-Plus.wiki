**_Library Under Construction (Available at the end of April)_**

Sets the **mapper factory** to use to create a new Mapper.

Existing Mapper instance is not affected by the change from mapper factory.

```csharp
// Use default batch size
DapperPlusManager.Entity<Order>("CustomKey")
                 .Table("CustomOrders");

DapperPlusManager.MapperFactory = mapper => mapper.BatchSize(500);

// Use batch size = 500;
DapperPlusManager.Entity<Order>("CustomKey")
                 .Table("CustomOrders");
```