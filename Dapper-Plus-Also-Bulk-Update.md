**_Library Under Construction (Available at the end of April)_**

The Dapper **AlsoBulkUpdate** method allow to **UPDATE** entities in a database table or a view using a lambda expression.

The lambda expression use the entity or the IEnumerable&lt;TEntity&gt; from the last **Bulk[Action]** or **ThenBulk[Action]** chained method. (The action can be an update, update, delete or merge operation).

## Dapper - Also Bulk Update and One to One Relation
The Dapper **AlsoBulkUpdate** method allow to update related item with an one to one relation.

### Example
Update an order and also update the related invoice.
```csharp
connection.BulkUpdate(order)
          .AlsoBulkUpdate(order => order.Invoice);
```

Update a list of orders and also update the related invoice for every order.
```csharp
connection.BulkUpdate(orders)
          .AlsoBulkUpdate(order => order.Invoice);
```

## Dapper - Also Bulk Update and One to Many Relation
The Dapper **AlsoBulkUpdate** method allow to update related item with an one to many relation.

### Example
Update an order and also update all related order items.
```csharp
connection.BulkUpdate(order)
          .AlsoBulkUpdate(order => order.Items);
```

Update a list of orders and also update all related order items for every order.
```csharp
connection.BulkUpdate(orders);
          .AlsoBulkUpdate(order => order.Items);
```

## Dapper - Also Bulk Update and Mixed Relation
The Dapper **AlsoBulkUpdate** method allow to update related item with any kind of relation.

### Example
Update an order, also update all related order items and also update the related invoice.
```csharp
connection.BulkUpdate(order)
          .AlsoBulkUpdate(order => order.Items, order => order.Invoice);
```

Update a list of orders, also update all related order items and also update the related invoice for every order.
```csharp
connection.BulkUpdate(orders)
          .AlsoBulkUpdate(order => order.Items, order => order.Invoice);
```

## Dapper - Also Bulk Update Chaining
The Dapper **AlsoBulkUpdate** method allow to chain multiple bulk operations method.

### Example
Update an order and also update all related order items. Update an invoice and also update all related invoice items.
```csharp
connection.BulkUpdate(order)
          .AlsoBulkUpdate(order => order.Items)
          .BulkUpdate(invoice)
          .AlsoBulkUpdate(invoice => invoice.Items);
```

Update a list of orders and also update all related order items for every order. Update a list of invoices and also update all related invoice items for every invoice.
```csharp
connection.BulkUpdate(orders)
          .AlsoBulkUpdate(order => order.Items)
          .BulkUpdate(invoices)
          .AlsoBulkUpdate(invoice => invoice.Items);
```