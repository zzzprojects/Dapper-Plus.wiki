**_Library Under Construction (Available at the end of April)_**

The Dapper **AlsoBulkMerge** method allow to **MERGE** entities in a database table or a view using a lambda expression.

The lambda expression use the entity or the IEnumerable&lt;TEntity&gt; from the last **Bulk[Action]** or **ThenBulk[Action]** chained method. (The action can be an merge, merge, merge or merge operation).

## Dapper - Also Bulk Merge and One to One Relation
The Dapper **AlsoBulkMerge** method allow to merge related item with an one to one relation.

### Example
Merge an order and also merge the related invoice.
```csharp
connection.BulkMerge(order)
          .AlsoBulkMerge(order => order.Invoice);
```

Merge a list of orders and also merge the related invoice for every order.
```csharp
connection.BulkMerge(orders)
          .AlsoBulkMerge(order => order.Invoice);
```

## Dapper - Also Bulk Merge and One to Many Relation
The Dapper **AlsoBulkMerge** method allow to merge related item with an one to many relation.

### Example
Merge an order and also merge all related order items.
```csharp
connection.BulkMerge(order)
          .AlsoBulkMerge(order => order.Items);
```

Merge a list of orders and also merge all related order items for every order.
```csharp
connection.BulkMerge(orders);
          .AlsoBulkMerge(order => order.Items);
```

## Dapper - Also Bulk Merge and Mixed Relation
The Dapper **AlsoBulkMerge** method allow to merge related item with any kind of relation.

### Example
Merge an order, also merge all related order items and also merge the related invoice.
```csharp
connection.BulkMerge(order)
          .AlsoBulkMerge(order => order.Items, order => order.Invoice);
```

Merge a list of orders, also merge all related order items and also merge the related invoice for every order.
```csharp
connection.BulkMerge(orders)
          .AlsoBulkMerge(order => order.Items, order => order.Invoice);
```

## Dapper - Also Bulk Merge Chaining
The Dapper **AlsoBulkMerge** method allow to chain multiple bulk operations method.

### Example
Merge an order and also merge all related order items. Merge an invoice and also merge all related invoice items.
```csharp
connection.BulkMerge(order)
          .AlsoBulkMerge(order => order.Items)
          .BulkMerge(invoice)
          .AlsoBulkMerge(invoice => invoice.Items);
```

Merge a list of orders and also merge all related order items for every order. Merge a list of invoices and also merge all related invoice items for every invoice.
```csharp
connection.BulkMerge(orders)
          .AlsoBulkMerge(order => order.Items)
          .BulkMerge(invoices)
          .AlsoBulkMerge(invoice => invoice.Items);
```