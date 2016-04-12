**_Library Under Construction (Available at the end of April)_**

The Dapper **BulkInsert** method allow to **INSERT** entities in a database table or a view.

## Dapper Plus - Bulk Insert Entity
The Dapper **BulkInsert** method allow inserting a single or multiple entities of the same type.

### Example
Insert a single order.
```csharp
connection.BulkInsert(order);
```

Insert multiple orders.
```csharp
connection.BulkInsert(order1, order2, order3);
```

## Dapper Plus - Bulk Insert IEnumerable&lt;TEntity&gt;
The Dapper **BulkInsert** method allow inserting a single enumerable or multiple enumerable of entities of the same type.

### Example
Insert a list of orders.
```csharp
connection.BulkInsert(orders);
```

Insert multiple list of orders.
```csharp
connection.BulkInsert(orders1, orders2, orders3);
```

## Dapper Plus - Bulk Insert with "One to One" Relation
The Dapper **BulkInsert** method allow inserting a related item with a "One to One" relation.

### Example
Insert an order and insert the related invoice.
```csharp
connection.BulkInsert(order, order => order.Invoice);
```

Insert a list of orders and insert the related invoice.
```csharp
connection.BulkInsert(orders, order => order.Invoice);
```

## Dapper Plus - Bulk Insert with "One to Many" Relation
The Dapper **BulkInsert** method allow inserting related items with a "One to Many" relation.

### Example
Insert an order and insert all related order items.
```csharp
connection.BulkInsert(order, order => order.Items);
```

Insert a list of orders and insert all order items related.
```csharp
connection.BulkInsert(orders, order => order.Items);
```

## Dapper Plus - Bulk Insert with "Mixed" Relation
The Dapper **BulkInsert** method allow inserting related item with any relation.

### Example
Insert an order, insert all related order items and insert the related invoice.
```csharp
connection.BulkInsert(order, order => order.Items, order => order.Invoice);
```

Insert a list of orders, insert all order items, and the invoice related.
```csharp
connection.BulkInsert(orders, order => order.Items, order => order.Invoice);
```

## Dapper Plus - Bulk Insert Chain Action
The Dapper **BulkInsert** method allow chaining multiple bulk operations method.

### Example
Insert an order and insert order items related. Insert an invoice and insert all invoice items related.
```csharp
connection.BulkInsert(order, order => order.Items)
          .BulkInsert(invoice, invoice => invoice.Items);
```

Insert a list of orders and insert order items related. Insert a list of invoices and insert all invoice items related.
```csharp
connection.BulkInsert(orders, order => order.Items)
          .BulkInsert(invoices, invoice => invoice.Items);
```