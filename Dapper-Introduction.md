# Dapper Plus - Bulk Operations for Dapper library
Like [Dapper](https://github.com/StackExchange/dapper-dot-net), 

**Dapper Plus** is a [NuGet library](https://github.com/zzzprojects/Eval-SQL.NET-Private/wiki/dapper-introduction/_edit) that you can add to your project that will extend your `IDbConnection` interface with high efficient Bulk Operations (Insert, Update, Delete and Merge).

It can be used with or without Dapper and it's compatible with all others Dapper packages.

### Example
```csharp
// MAP entity
DapperPlusManager.Entity<Order>().Table("Orders").Key(x => x.ID).Identity(x => x.ID);

// SAVE entity
connection.BulkInsert(orders)
          .AlsoInsert(order => order.Items);
          .Include(order => order.ThenMerge(order => order.Invoice)
                                 .AsloMerge(invoice => invoice.Items))
          .AlsoMerge(order => order.shippingAddress);	
```
## Mapper
Dapper Plus Mapper allow to map the conceptual model (Entity) with the storage model (Database) and configure option to perform Bulk Operations.
```csharp
DapperPlusManager.Entity<Order>().Table("Orders")
                                 .Key(x => x.ID)
                                 .Identity(x => x.ID)
                                 .BatchSize(200);
```

## Bulk Operations
**Bulk Operations** allow to perform a bulk insert, update, delete or merge and include related child items.
```csharp
connection.BulkInsert(orders, order => order.Items)
          .BulkInsert(invoices, invoice => invoice.Items)
          .BulkMerge(shippingAddresses);
```
## Also Bulk Operations
**Also Bulk Operations** allow to perform a bulk insert, update, delete or merge using the current items without modifying the current items.

In this example, the current items is the orders.
```csharp
connection.BulkInsert(orders)
          .AlsoInsert(order => order => order.Items)
          .AlsoInsert(order => order.Invoice)
          .AlsoInsert(order => order.Invoice.Items)
          .AlsoMerge(order => order.shippingAddress);
```
## Then Bulk Operations
**Then Bulk Operations** allow to perform a bulk insert, update, delete or merge using the current items and modify the current item.
```csharp
connection.BulkInsert(orders, order => order.Items)
          .AlsoMerge(order => order.shippingAddress)
          .ThenInsert(order => order.Invoice)
          .AsloInsert(invoice => invoice.Items);
```

## Include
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