**_Library Under Construction (Available at the end of April)_**

The Dapper **ThenBulkDelete** method allow to **DELETE** entities in a database table or a view using a lambda expression.

The lambda expression use the entity or the IEnumerable&lt;TEntity&gt; from the last **Bulk[Action]** or **ThenBulk[Action]** chained method. (The action can be an delete, update, delete or merge operation).

## Dapper - Then Bulk Delete and One to One Relation
The Dapper **ThenBulkDelete** method allow to delete related item with an one to one relation.

### Example
Delete an order and then delete the related invoice.
```csharp
connection.BulkDelete(orderTransaction)
          .ThenBulkDelete(transaction => transaction.order)
          .ThenBulkDelete(order => order.Invoice);
```

Delete a list of orders and then delete the related invoice for every order.
```csharp
connection.BulkDelete(orderTransaction)
          .ThenBulkDelete(transaction => transaction.orders)
          .ThenBulkDelete(order => order.Invoice);
```

## Dapper - Then Bulk Delete and One to Many Relation
The Dapper **ThenBulkDelete** method allow to delete related item with an one to many relation.

### Example
Delete an order and then delete all related order items.
```csharp
connection.BulkDelete(orderTransaction)
          .ThenBulkDelete(transaction => transaction.order)
          .ThenBulkDelete(order => order.Items);
```

Delete a list of orders and then delete all related order items for every order.
```csharp
connection.BulkDelete(orderTransaction)
          .ThenBulkDelete(transaction => transaction.orders);
          .ThenBulkDelete(order => order.Items);
```

## Dapper - Then Bulk Delete Chaining
The Dapper **ThenBulkDelete** method allow to chain multiple bulk operations method.

### Example
Delete an order and then delete all related order items. Delete an invoice and then delete all related invoice items.
```csharp
connection.BulkDelete(orderTransaction)
          .ThenBulkDelete(transaction => transaction.order)
          .ThenBulkDelete(order => order.Items)
          .BulkDelete(invoiceTransaction)
          .ThenBulkDelete(transaction => transaction.invoice)
          .ThenBulkDelete(invoice => invoice.Items);
```

Delete a list of orders and then delete all related order items for every order. Delete a list of invoices and then delete all related invoice items for every invoice.
```csharp
connection.BulkDelete(orderTransaction)
          .ThenBulkDelete(transaction => transaction.orders)
          .ThenBulkDelete(order => order.Items)
          .BulkDelete(invoiceTransaction)
          .ThenBulkDelete(transaction => transaction.invoices)
          .ThenBulkDelete(invoice => invoice.Items);
```