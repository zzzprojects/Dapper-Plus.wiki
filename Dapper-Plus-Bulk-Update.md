**_Library Under Construction (Available at the end of April)_**

The Dapper Plus **BulkUpdate** method allow to **UPDATE** entities in a database table or a view.

## Dapper Plus - Bulk Update Entity
The Dapper Plus **BulkUpdate** method allow updating a single or multiple entities of the same type.

### Example
Update a single order.
```csharp
connection.BulkUpdate(order);
```

Update multiple orders.
```csharp
connection.BulkUpdate(order1, order2, order3);
```

## Dapper Plus - Bulk Update IEnumerable&lt;TEntity&gt;
The Dapper Plus **BulkUpdate** method allow updating a single enumerable or multiple enumerable of entities of the same type.

### Example
Update a list of orders.
```csharp
connection.BulkUpdate(orders);
```

Update multiple list of orders.
```csharp
connection.BulkUpdate(orders1, orders2, orders3);
```

## Dapper Plus - Bulk Update with "One to One" Relation
The Dapper Plus **BulkUpdate** method allow updating a related item with a "One to One" relation.

### Example
Update an order and the related invoice.
```csharp
connection.BulkUpdate(order, order => order.Invoice);
```

Update a list of orders and the related invoice to every order.
```csharp
connection.BulkUpdate(orders, order => order.Invoice);
```

## Dapper Plus - Bulk Update with "One to Many" Relation
The Dapper Plus **BulkUpdate** method allow updating related items with a "One to Many" relation.

### Example
Update an order and all related items.
```csharp
connection.BulkUpdate(order, order => order.Items);
```

Update a list of orders and all related items to every order.
```csharp
connection.BulkUpdate(orders, order => order.Items);
```

## Dapper Plus - Bulk Update with "Mixed" Relation
The Dapper Plus **BulkUpdate** method allow updating related item(s) with any relation.

### Example
Update an order, all related items, and the related invoice.
```csharp
connection.BulkUpdate(order, order => order.Items, order => order.Invoice);
```

Update a list of orders, all related items to every order, and the related invoice to every order.
```csharp
connection.BulkUpdate(orders, order => order.Items, order => order.Invoice);
```

## Dapper Plus - Bulk Update Chain Action
The Dapper Plus **BulkUpdate** method allow chaining multiple bulk action methods.

### Example
Update an order and all related items. Update an invoice and all related invoice items.
```csharp
connection.BulkUpdate(order, order => order.Items)
          .BulkUpdate(invoice, invoice => invoice.Items);
```

Update a list of orders and all related items to every order. Update a list of invoices and all related items to every invoice.
```csharp
connection.BulkUpdate(orders, order => order.Items)
          .BulkUpdate(invoices, invoice => invoice.Items);
```