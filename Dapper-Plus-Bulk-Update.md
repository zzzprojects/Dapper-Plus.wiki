**_Library Under Construction (Available at the end of April)_**

The Dapper **BulkUpdate** method allow to **UPDATE** entities in a database table or a view.

## Dapper - Bulk Update Entity
The Dapper **BulkUpdate** method allow to update a single or many single entity of the same type.

### Example
Update a single order.
```csharp
connection.BulkUpdate(order);
```

Update many single order.
```csharp
connection.BulkUpdate(order1, order2, order3);
```

## Dapper - Bulk Update IEnumerable&lt;TEntity&gt;
The Dapper **BulkUpdate** method allow to update a single enumerable or many enumerable of entities of the same type.

### Example
Update a list of orders.
```csharp
connection.BulkUpdate(orders);
```

Update many list of orders.
```csharp
connection.BulkUpdate(orders1, orders2, orders3);
```

## Dapper - Bulk Update and One to One Relation
The Dapper **BulkUpdate** method allow to update related item with an one to one relation.

### Example
Update an order and update the related invoice.
```csharp
connection.BulkUpdate(order, order => order.Invoice);
```

Update a list of orders and update the related invoice for every order.
```csharp
connection.BulkUpdate(orders, order => order.Invoice);
```

## Dapper - Bulk Update and One to Many Relation
The Dapper **BulkUpdate** method allow to update related item with an one to many relation.

### Example
Update an order and update all related order items.
```csharp
connection.BulkUpdate(order, order => order.Items);
```

Update a list of orders and update all related order items for every order.
```csharp
connection.BulkUpdate(orders, order => order.Items);
```

## Dapper - Bulk Update and Mixed Relation
The Dapper **BulkUpdate** method allow to update related item with any kind of relation.

### Example
Update an order, update all related order items and update the related invoice.
```csharp
connection.BulkUpdate(order, order => order.Items, order => order.Invoice);
```

Update a list of orders, update all related order items and update the related invoice for every order.
```csharp
connection.BulkUpdate(orders, order => order.Items, order => order.Invoice);
```

## Dapper - Bulk Update Chaining
The Dapper **BulkUpdate** method allow to chain multiple bulk operations method.

### Example
Update an order and update all related order items. Update an invoice and update all related invoice items.
```csharp
connection.BulkUpdate(order, order => order.Items)
          .BulkUpdate(invoice, invoice => invoice.Items);
```

Update a list of orders and update all related order items for every order. Update a list of invoices and update all related invoice items for every invoice.
```csharp
connection.BulkUpdate(orders, order => order.Items)
          .BulkUpdate(invoices, invoice => invoice.Items);
```