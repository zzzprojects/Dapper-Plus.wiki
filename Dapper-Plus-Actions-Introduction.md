**_Library Under Construction (Available at the end of April)_**

## Bulk Actions
**Bulk Actions** allow to perform a bulk insert, update, delete or merge and include related child items.
```csharp
connection.BulkInsert(orders, order => order.Items)
          .BulkInsert(invoices, invoice => invoice.Items)
          .BulkMerge(shippingAddresses);
```
## Also Bulk Actions
**Also Bulk Actions** allow to perform a bulk insert, update, delete or merge using the current items without modifying the current items.

In this example, the current items is the orders.
```csharp
connection.BulkInsert(orders)
          .AlsoInsert(order => order => order.Items)
          .AlsoInsert(order => order.Invoice)
          .AlsoInsert(order => order.Invoice.Items)
          .AlsoMerge(order => order.shippingAddress);
```
## Then Bulk Actions
**Then Bulk Actions** allow to perform a bulk insert, update, delete or merge using the current items and modify the current item.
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