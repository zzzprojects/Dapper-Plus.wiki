**_Library Under Construction (Available at the end of April)_**

The Dapper **ThenBulkUpdate** method allow to **UPDATE** entities in a database table or a view using a lambda expression.

The lambda expression use the entity or the IEnumerable&lt;TEntity&gt; from the last **Bulk[Action]** or **ThenBulk[Action]** chained method. (The action can be an update, update, delete or merge operation).

## Dapper - Then Bulk Update and One to One Relation
The Dapper **ThenBulkUpdate** method allow to update related item with an one to one relation.

### Example
Update an order and then update the related invoice.
```csharp
connection.BulkUpdate(orderTransaction)
          .ThenBulkUpdate(transaction => transaction.order)
          .ThenBulkUpdate(order => order.Invoice);
```

Update a list of orders and then update the related invoice for every order.
```csharp
connection.BulkUpdate(orderTransaction)
          .ThenBulkUpdate(transaction => transaction.orders)
          .ThenBulkUpdate(order => order.Invoice);
```

## Dapper - Then Bulk Update and One to Many Relation
The Dapper **ThenBulkUpdate** method allow to update related item with an one to many relation.

### Example
Update an order and then update all related order items.
```csharp
connection.BulkUpdate(orderTransaction)
          .ThenBulkUpdate(transaction => transaction.order)
          .ThenBulkUpdate(order => order.Items);
```

Update a list of orders and then update all related order items for every order.
```csharp
connection.BulkUpdate(orderTransaction)
          .ThenBulkUpdate(transaction => transaction.orders);
          .ThenBulkUpdate(order => order.Items);
```

## Dapper - Then Bulk Update Chaining
The Dapper **ThenBulkUpdate** method allow to chain multiple bulk operations method.

### Example
Update an order and then update all related order items. Update an invoice and then update all related invoice items.
```csharp
connection.BulkUpdate(orderTransaction)
          .ThenBulkUpdate(transaction => transaction.order)
          .ThenBulkUpdate(order => order.Items)
          .BulkUpdate(invoiceTransaction)
          .ThenBulkUpdate(transaction => transaction.invoice)
          .ThenBulkUpdate(invoice => invoice.Items);
```

Update a list of orders and then update all related order items for every order. Update a list of invoices and then update all related invoice items for every invoice.
```csharp
connection.BulkUpdate(orderTransaction)
          .ThenBulkUpdate(transaction => transaction.orders)
          .ThenBulkUpdate(order => order.Items)
          .BulkUpdate(invoiceTransaction)
          .ThenBulkUpdate(transaction => transaction.invoices)
          .ThenBulkUpdate(invoice => invoice.Items);
```