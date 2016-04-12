**_Library Under Construction (Available at the end of April)_**

The Dapper Plus **BulkMerge** method allow to **MERGE** entities in a database table or a view.

## Dapper Plus - Bulk Merge Entity
The Dapper Plus **BulkMerge** method allow merging a single or multiple entities of the same type.

### Example
Merge a single order.
```csharp
connection.BulkMerge(order);
```

Merge multiple orders.
```csharp
connection.BulkMerge(order1, order2, order3);
```

## Dapper Plus - Bulk Merge IEnumerable&lt;TEntity&gt;
The Dapper Plus **BulkMerge** method allow merging a single enumerable or multiple enumerable of entities of the same type.

### Example
Merge a list of orders.
```csharp
connection.BulkMerge(orders);
```

Merge multiple list of orders.
```csharp
connection.BulkMerge(orders1, orders2, orders3);
```

## Dapper Plus - Bulk Merge with "One to One" Relation
The Dapper Plus **BulkMerge** method allow merging a related item with a "One to One" relation.

### Example
Merge an order and the related invoice.
```csharp
connection.BulkMerge(order, order => order.Invoice);
```

Merge a list of orders and the related invoice to every order.
```csharp
connection.BulkMerge(orders, order => order.Invoice);
```

## Dapper Plus - Bulk Merge with "One to Many" Relation
The Dapper Plus **BulkMerge** method allow merging related items with a "One to Many" relation.

### Example
Merge an order and all related items.
```csharp
connection.BulkMerge(order, order => order.Items);
```

Merge a list of orders and all related items to every order.
```csharp
connection.BulkMerge(orders, order => order.Items);
```

## Dapper Plus - Bulk Merge with "Mixed" Relation
The Dapper Plus **BulkMerge** method allow merging related item(s) with any relation.

### Example
Merge an order, all related items, and the related invoice.
```csharp
connection.BulkMerge(order, order => order.Items, order => order.Invoice);
```

Merge a list of orders, all related items to every order, and the related invoice to every order.
```csharp
connection.BulkMerge(orders, order => order.Items, order => order.Invoice);
```

## Dapper Plus - Bulk Merge Chain Action
The Dapper Plus **BulkMerge** method allow chaining multiple bulk action methods.

### Example
Merge an order and all related items. Merge an invoice and all related invoice items.
```csharp
connection.BulkMerge(order, order => order.Items)
          .BulkMerge(invoice, invoice => invoice.Items);
```

Merge a list of orders and all related items to every order. Merge a list of invoices and all related items to every invoice.
```csharp
connection.BulkMerge(orders, order => order.Items)
          .BulkMerge(invoices, invoice => invoice.Items);
```