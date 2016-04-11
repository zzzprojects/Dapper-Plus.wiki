**_Library Under Construction (Available at the end of April)_**

The Dapper **AlsoBulkDelete** method allow to **DELETE** entities in a database table or a view using a lambda expression.

The lambda expression use the entity or the IEnumerable&lt;TEntity&gt; from the last **Bulk[Action]** or **ThenBulk[Action]** chained method. (The action can be an delete, delete, delete or merge operation).

## Dapper - Also Bulk Delete and One to One Relation
The Dapper **AlsoBulkDelete** method allow to delete related item with an one to one relation.

### Example
Delete an order and also delete the related invoice.
```csharp
connection.BulkDelete(order)
          .AlsoBulkDelete(order => order.Invoice);
```

Delete a list of orders and also delete the related invoice for every order.
```csharp
connection.BulkDelete(orders)
          .AlsoBulkDelete(order => order.Invoice);
```

## Dapper - Also Bulk Delete and One to Many Relation
The Dapper **AlsoBulkDelete** method allow to delete related item with an one to many relation.

### Example
Delete an order and also delete all related order items.
```csharp
connection.BulkDelete(order)
          .AlsoBulkDelete(order => order.Items);
```

Delete a list of orders and also delete all related order items for every order.
```csharp
connection.BulkDelete(orders);
          .AlsoBulkDelete(order => order.Items);
```

## Dapper - Also Bulk Delete and Mixed Relation
The Dapper **AlsoBulkDelete** method allow to delete related item with any kind of relation.

### Example
Delete an order, also delete all related order items and also delete the related invoice.
```csharp
connection.BulkDelete(order)
          .AlsoBulkDelete(order => order.Items, order => order.Invoice);
```

Delete a list of orders, also delete all related order items and also delete the related invoice for every order.
```csharp
connection.BulkDelete(orders)
          .AlsoBulkDelete(order => order.Items, order => order.Invoice);
```

## Dapper - Also Bulk Delete Chaining
The Dapper **AlsoBulkDelete** method allow to chain multiple bulk operations method.

### Example
Delete an order and also delete all related order items. Delete an invoice and also delete all related invoice items.
```csharp
connection.BulkDelete(order)
          .AlsoBulkDelete(order => order.Items)
          .BulkDelete(invoice)
          .AlsoBulkDelete(invoice => invoice.Items);
```

Delete a list of orders and also delete all related order items for every order. Delete a list of invoices and also delete all related invoice items for every invoice.
```csharp
connection.BulkDelete(orders)
          .AlsoBulkDelete(order => order.Items)
          .BulkDelete(invoices)
          .AlsoBulkDelete(invoice => invoice.Items);
```