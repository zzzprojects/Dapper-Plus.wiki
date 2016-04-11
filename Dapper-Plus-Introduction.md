**_Library Under Construction (Available at the end of April)_**

Like [Dapper](https://github.com/StackExchange/dapper-dot-net), 

**Dapper Plus** is a NuGet library _(Available Soon)_ that you can add to your project that will extend your `IDbConnection` interface with high efficient Bulk Actions Helpers (Insert, Update, Delete and Merge).

It can be used with or without Dapper and it's compatible with all others Dapper packages.

### Example
```csharp
// CONFIGURE & MAP entity
DapperPlusManager.Entity<Order>().Table("Orders").Identity(x => x.ID);

// CHAIN & SAVE entity
connection.BulkInsert(orders)
          .AlsoInsert(order => order.Items);
          .Include(order => order.ThenMerge(order => order.Invoice)
                                 .AsloMerge(invoice => invoice.Items))
          .AlsoMerge(order => order.ShippingAddress);	
```
## Mapper
Dapper Plus Mapper allow to map the conceptual model (Entity) with the storage model (Database) and configure option to perform Bulk Actions.
```csharp
DapperPlusManager.Entity<Order>().Table("Orders")
                                 .Identity(x => x.ID)
                                 .BatchSize(200);
```

## Bulk Actions
**Bulk Actions** allow to perform a bulk insert, update, delete or merge and include related child items.
```csharp
connection.BulkInsert(orders, order => order.Items)
          .BulkInsert(invoices, invoice => invoice.Items)
          .BulkMerge(shippingAddresses);
```
### Also Bulk Actions
**Also Bulk Actions** allow to perform bulk action with a lambda expression using entities from the last Bulk[Action] or ThenBulk[Action] used.

In this example, the current items is the orders.
```csharp
connection.BulkInsert(orders)
          .AlsoInsert(order => order => order.Items)
          .AlsoInsert(order => order.Invoice)
          .AlsoInsert(order => order.Invoice.Items)
          .AlsoMerge(order => order.shippingAddress);
```
### Then Bulk Actions
**Then Bulk Actions** allow to perform a bulk insert, update, delete or merge using the current items and modify the current item.
```csharp
connection.BulkInsert(orders, order => order.Items)
          .AlsoMerge(order => order.shippingAddress)
          .ThenInsert(order => order.Invoice)
          .AsloInsert(invoice => invoice.Items);
```

### Include
Include allow to include bulk operations which will modify the current item only inside the include methods.
```csharp
connection.BulkInsert(orders)
          .AlsoInsert(order => order.Items);
          .Include(order => order.ThenMerge(order => order.Invoice)
                                 .AsloMerge(invoice => invoice.Items))
          .AlsoMerge(order => order.shippingAddress);		
```
## DB Provider Supported
- SQL Server 2008+
- SQL Azure
- SQL Compact
- SQLite
- MySQL
- PostgreSQL _(Under Development)_
- Oracle _(Under Development)_