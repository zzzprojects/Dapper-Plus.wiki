**_Library Under Construction (Available at the end of April)_**

The Dapper **ThenBulkInsert** method allow to **INSERT** entities in a database table or a view using a lambda expression.

The lambda expression use the entity or the IEnumerable&lt;TEntity&gt; from the last **Bulk[Action]** or **ThenBulk[Action]** chained method. (The action can be an insert, update, delete or merge operation).

## Dapper - Then Bulk Insert and One to One Relation
The Dapper **ThenBulkInsert** method allow to insert related item with an one to one relation.

### Example
Insert an order and then insert the related invoice.
```csharp
connection.BulkInsert(orderTransaction)
          .ThenBulkInsert(transaction => transaction.order)
          .ThenBulkInsert(order => order.Invoice);
```

Insert a list of orders and then insert the related invoice for every order.
```csharp
connection.BulkInsert(orderTransaction)
          .ThenBulkInsert(transaction => transaction.orders)
          .ThenBulkInsert(order => order.Invoice);
```

## Dapper - Then Bulk Insert and One to Many Relation
The Dapper **ThenBulkInsert** method allow to insert related item with an one to many relation.

### Example
Insert an order and then insert all related order items.
```csharp
connection.BulkInsert(orderTransaction)
          .ThenBulkInsert(transaction => transaction.order)
          .ThenBulkInsert(order => order.Items);
```

Insert a list of orders and then insert all related order items for every order.
```csharp
connection.BulkInsert(orderTransaction)
          .ThenBulkInsert(transaction => transaction.orders);
          .ThenBulkInsert(order => order.Items);
```

## Dapper - Then Bulk Insert Chaining
The Dapper **ThenBulkInsert** method allow to chain multiple bulk operations method.

### Example
Insert an order and then insert all related order items. Insert an invoice and then insert all related invoice items.
```csharp
connection.BulkInsert(orderTransaction)
          .ThenBulkInsert(transaction => transaction.order)
          .ThenBulkInsert(order => order.Items)
          .BulkInsert(invoiceTransaction)
          .ThenBulkInsert(transaction => transaction.invoice)
          .ThenBulkInsert(invoice => invoice.Items);
```

Insert a list of orders and then insert all related order items for every order. Insert a list of invoices and then insert all related invoice items for every invoice.
```csharp
connection.BulkInsert(orderTransaction)
          .ThenBulkInsert(transaction => transaction.orders)
          .ThenBulkInsert(order => order.Items)
          .BulkInsert(invoiceTransaction)
          .ThenBulkInsert(transaction => transaction.invoices)
          .ThenBulkInsert(invoice => invoice.Items);
```