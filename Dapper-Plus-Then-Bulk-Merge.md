**_Library Under Construction (Available at the end of April)_**

The Dapper **ThenBulkMerge** method allow to **MERGE** entities in a database table or a view using a lambda expression.

The lambda expression use the entity or the IEnumerable&lt;TEntity&gt; from the last **Bulk[Action]** or **ThenBulk[Action]** chained method. (The action can be an merge, update, merge or merge operation).

## Dapper - Then Bulk Merge and One to One Relation
The Dapper **ThenBulkMerge** method allow to merge related item with an one to one relation.

### Example
Merge an order and then merge the related invoice.
```csharp
connection.BulkMerge(orderTransaction)
          .ThenBulkMerge(transaction => transaction.order)
          .ThenBulkMerge(order => order.Invoice);
```

Merge a list of orders and then merge the related invoice for every order.
```csharp
connection.BulkMerge(orderTransaction)
          .ThenBulkMerge(transaction => transaction.orders)
          .ThenBulkMerge(order => order.Invoice);
```

## Dapper - Then Bulk Merge and One to Many Relation
The Dapper **ThenBulkMerge** method allow to merge related item with an one to many relation.

### Example
Merge an order and then merge all related order items.
```csharp
connection.BulkMerge(orderTransaction)
          .ThenBulkMerge(transaction => transaction.order)
          .ThenBulkMerge(order => order.Items);
```

Merge a list of orders and then merge all related order items for every order.
```csharp
connection.BulkMerge(orderTransaction)
          .ThenBulkMerge(transaction => transaction.orders);
          .ThenBulkMerge(order => order.Items);
```

## Dapper - Then Bulk Merge Chaining
The Dapper **ThenBulkMerge** method allow to chain multiple bulk operations method.

### Example
Merge an order and then merge all related order items. Merge an invoice and then merge all related invoice items.
```csharp
connection.BulkMerge(orderTransaction)
          .ThenBulkMerge(transaction => transaction.order)
          .ThenBulkMerge(order => order.Items)
          .BulkMerge(invoiceTransaction)
          .ThenBulkMerge(transaction => transaction.invoice)
          .ThenBulkMerge(invoice => invoice.Items);
```

Merge a list of orders and then merge all related order items for every order. Merge a list of invoices and then merge all related invoice items for every invoice.
```csharp
connection.BulkMerge(orderTransaction)
          .ThenBulkMerge(transaction => transaction.orders)
          .ThenBulkMerge(order => order.Items)
          .BulkMerge(invoiceTransaction)
          .ThenBulkMerge(transaction => transaction.invoices)
          .ThenBulkMerge(invoice => invoice.Items);
```