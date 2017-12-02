# Documentation moved [here](http://dapper-plus.net/dapper-plus-actions)

## Bulk Actions
The Dapper Plus Bulk[Action] method allow to [Action] entities in a database table or a view
- [Bulk Insert](https://github.com/zzzprojects/Dapper-Plus/wiki/dapper-plus-bulk-insert)
- [Bulk Update](https://github.com/zzzprojects/Dapper-Plus/wiki/dapper-plus-bulk-update)
- [Bulk Delete](https://github.com/zzzprojects/Dapper-Plus/wiki/dapper-plus-bulk-delete)
- [Bulk Merge](https://github.com/zzzprojects/Dapper-Plus/wiki/dapper-plus-bulk-merge)

### Example
```csharp
connection.BulkInsert(orders, order => order.Items)
          .BulkInsert(invoices, invoice => invoice.Items)
          .BulkMerge(shippingAddresses);
```

## Also Bulk Actions
The Dapper Plus AlsoBulk[Action] method allow to [Action] entities in a database table or a view using a lambda expression.

The lambda expression use the entity or the IEnumerable<TEntity> from the last Bulk[Action] or ThenBulk[Action] chained method. (The action can be an insert, update, delete or merge operation).

- [Aslo Bulk Insert](https://github.com/zzzprojects/Dapper-Plus/wiki/dapper-plus-also-bulk-insert)
- [Aslo Bulk Update](https://github.com/zzzprojects/Dapper-Plus/wiki/dapper-plus-also-bulk-update)
- [Aslo Bulk Delete](https://github.com/zzzprojects/Dapper-Plus/wiki/dapper-plus-also-bulk-delete)
- [Aslo Bulk Merge](https://github.com/zzzprojects/Dapper-Plus/wiki/dapper-plus-also-bulk-merge)

### Example
```csharp
connection.BulkInsert(orders)
          .AlsoInsert(order => order.Items)
          .AlsoInsert(order => order.Invoice)
          .AlsoInsert(order => order.Invoice.Items);
```

## Then Bulk Actions
The Dapper Plus ThenBulk[Action] method allow to [Action] entities in a database table or a view using a lambda expression.

The lambda expression use the entity or the IEnumerable<TEntity> from the last Bulk[Action] or ThenBulk[Action] chained method. (The action can be an insert, update, delete or merge operation).

- [Then Bulk Insert](https://github.com/zzzprojects/Dapper-Plus/wiki/dapper-plus-then-bulk-insert)
- [Then Bulk Update](https://github.com/zzzprojects/Dapper-Plus/wiki/dapper-plus-then-bulk-update)
- [Then Bulk Delete](https://github.com/zzzprojects/Dapper-Plus/wiki/dapper-plus-then-bulk-delete)
- [Then Bulk Merge](https://github.com/zzzprojects/Dapper-Plus/wiki/dapper-plus-then-bulk-merge)

```csharp
connection.BulkInsert(orders)
          .AlsoInsert(order => order.Items)
          .ThenInsert(order => order.Invoice)
          .ThenInsert(invoice => invoice.Items);
```

## Include Actions
The Dapper Plus Include method allow resolving issues with multiple "ThenBulk[Action]" method.

- [Include Actions](https://github.com/zzzprojects/Dapper-Plus/wiki/dapper-plus-include-actions)

```csharp
connection.BulkInsert(orders)
          .Include(x => x.ThenInsert(order => order.Items)
                         .ThenInsert(orderItem => orderItem.Metas))
          .Include(x => x.ThenInsert(order => order.Invoice)
                         .ThenInsert(Invoice => invoice.Items));	
```

## Transaction
All Dapper Plus extension methods are also available on the `IDbTransaction` interface
```csharp
transaction.BulkInsert(orders)
          .Include(x => x.ThenInsert(order => order.Items)
                         .ThenInsert(orderItem => orderItem.Metas))
          .Include(x => x.ThenInsert(order => order.Invoice)
                         .ThenInsert(Invoice => invoice.Items));   	
```