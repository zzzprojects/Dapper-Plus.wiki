**_Library Under Construction (Available at the end of April)_**

The Dapper **BulkMerge** method allow to **MERGE** entities in a database table or a view.

## Dapper - Bulk Merge Entity
The Dapper **BulkMerge** method allow to merge a single or many single entity of the same type.

### Example
Merge a single order.
```csharp
connection.BulkMerge(order);
```

Merge many single order.
```csharp
connection.BulkMerge(order1, order2, order3);
```

## Dapper - Bulk Merge IEnumerable&lt;TEntity&gt;
The Dapper **BulkMerge** method allow to merge a single enumerable or many enumerable of entities of the same type.

### Example
Merge a list of orders.
```csharp
connection.BulkMerge(orders);
```

Merge many list of orders.
```csharp
connection.BulkMerge(orders1, orders2, orders3);
```

## Dapper - Bulk Merge and One to One Relation
The Dapper **BulkMerge** method allow to merge related item with an one to one relation.

### Example
Merge an order and merge the related invoice.
```csharp
connection.BulkMerge(order, order => order.Invoice);
```

Merge a list of orders and merge the related invoice for every order.
```csharp
connection.BulkMerge(orders, order => order.Invoice);
```

## Dapper - Bulk Merge and One to Many Relation
The Dapper **BulkMerge** method allow to merge related item with an one to many relation.

### Example
Merge an order and merge all related order items.
```csharp
connection.BulkMerge(order, order => order.Items);
```

Merge a list of orders and merge all related order items for every order.
```csharp
connection.BulkMerge(orders, order => order.Items);
```

## Dapper - Bulk Merge and Mixed Relation
The Dapper **BulkMerge** method allow to merge related item with any kind of relation.

### Example
Merge an order, merge all related order items and merge the related invoice.
```csharp
connection.BulkMerge(order, order => order.Items, order => order.Invoice);
```

Merge a list of orders, merge all related order items and merge the related invoice for every order.
```csharp
connection.BulkMerge(orders, order => order.Items, order => order.Invoice);
```

## Dapper - Bulk Merge Chaining
The Dapper **BulkMerge** method allow to chain multiple bulk operations method.

### Example
Merge an order and merge all related order items. Merge an invoice and merge all related invoice items.
```csharp
connection.BulkMerge(order, order => order.Items)
          .BulkMerge(invoice, invoice => invoice.Items);
```

Merge a list of orders and merge all related order items for every order. Merge a list of invoices and merge all related invoice items for every invoice.
```csharp
connection.BulkMerge(orders, order => order.Items)
          .BulkMerge(invoices, invoice => invoice.Items);
```