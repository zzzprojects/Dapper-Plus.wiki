**_Library Under Construction (Available at the end of April)_**

The Dapper Plus **ThenBulkUpdate** method allow to **UPDATE** entities in a database table or a view using a lambda expression.

The lambda expression use the entity or the IEnumerable&lt;TEntity&gt; from the last **Bulk[Action]** or **ThenBulk[Action]** chained method. (The action can be an insert, update, delete or merge operation).

## Dapper - Then Bulk Update with "One to One" Relation
The Dapper Plus **ThenBulkUpdate** method allow updating a related item with a "One to One" relation.

### Example
Update an order and then insert the related invoice.
```csharp
connection.BulkUpdate(orderTransaction)
          .ThenBulkUpdate(transaction => transaction.order)
          .ThenBulkUpdate(order => order.Invoice);
```

Update a list of orders and then insert the related invoice to every order.
```csharp
connection.BulkUpdate(orderTransaction)
          .ThenBulkUpdate(transaction => transaction.orders)
          .ThenBulkUpdate(order => order.Invoice);
```

## Dapper - Then Bulk Update with "One to Many" Relation
The Dapper Plus **ThenBulkUpdate** method allow updating related items with a "One to Many" relation.

### Example
Update an order and then all related items.
```csharp
connection.BulkUpdate(orderTransaction)
          .ThenBulkUpdate(transaction => transaction.order)
          .ThenBulkUpdate(order => order.Items);
```

Update a list of orders and then all related items to every order.
```csharp
connection.BulkUpdate(orderTransaction)
          .ThenBulkUpdate(transaction => transaction.orders);
          .ThenBulkUpdate(order => order.Items);
```

## Dapper - Then Bulk Update Chaining
The Dapper Plus **ThenBulkUpdate** method allow chaining multiple bulk action methods.

### Example
Update an order and then all related items. Update an invoice and then all related items.
```csharp
connection.BulkUpdate(orderTransaction)
          .ThenBulkUpdate(transaction => transaction.order)
          .ThenBulkUpdate(order => order.Items)
          .BulkUpdate(invoiceTransaction)
          .ThenBulkUpdate(transaction => transaction.invoice)
          .ThenBulkUpdate(invoice => invoice.Items);
```

Update a list of orders and then all related items to every order. Update a list of invoices and then all related items to every invoice.
```csharp
connection.BulkUpdate(orderTransaction)
          .ThenBulkUpdate(transaction => transaction.orders)
          .ThenBulkUpdate(order => order.Items)
          .BulkUpdate(invoiceTransaction)
          .ThenBulkUpdate(transaction => transaction.invoices)
          .ThenBulkUpdate(invoice => invoice.Items);
```