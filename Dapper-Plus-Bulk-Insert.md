**_Library Under Construction (Available at the end of April)_**

The Dapper **BulkInsert** method allow to **INSERT** entities in a database table or a view.

## Dapper - Bulk Insert Entity
The Dapper **BulkInsert** method allow to insert a single or many single entity of the same type.

### Example
Insert a single order.
```csharp
connection.BulkInsert(order);
```

Insert many single order.
```csharp
connection.BulkInsert(order1, order2, order3);
```

## Dapper - Bulk Insert IEnumerable&lt;TEntity&gt;
The Dapper **BulkInsert** method allow to insert a single enumerable or many enumerable of entities of the same type.

### Example
Insert a list of orders.
```csharp
connection.BulkInsert(orders);
```

Insert many list of orders.
```csharp
connection.BulkInsert(orders1, orders2, orders3);
```

## Dapper - Bulk Insert and One to One Relation
The Dapper **BulkInsert** method allow to insert related item with an one to one relation.

### Example
Insert an order and insert the related invoice.
```csharp
connection.BulkInsert(order, order => order.Invoice);
```

Insert a list of orders and insert the related invoice for every order.
```csharp
connection.BulkInsert(orders, order => order.Invoice);
```

## Dapper - Bulk Insert and One to Many Relation
The Dapper **BulkInsert** method allow to insert related item with an one to many relation.

### Example
Insert an order and insert all related order items.
```csharp
connection.BulkInsert(order, order => order.Items);
```

Insert a list of orders and insert all related order items for every order.
```csharp
connection.BulkInsert(orders, order => order.Items);
```

## Dapper - Bulk Insert and Mixed Relation
The Dapper **BulkInsert** method allow to insert related item with any kind of relation.

### Example
Insert an order, insert all related order items and insert the related invoice.
```csharp
connection.BulkInsert(order, order => order.Items, order => order.Invoice);
```

Insert a list of orders, insert all related order items and insert the related invoice for every order.
```csharp
connection.BulkInsert(orders, order => order.Items, order => order.Invoice);
```

## Dapper - Bulk Insert Chaining
The Dapper **BulkInsert** method allow to chain multiple bulk operations method.

### Example
Insert an order and insert all related order items. Insert an invoice and insert all related invoice items.
```csharp
connection.BulkInsert(order, order => order.Items)
          .BulkInsert(invoice, invoice => invoice.Items);
```

Insert a list of orders and insert all related order items for every order. Insert a list of invoices and insert all related invoice items for every invoice.
```csharp
connection.BulkInsert(orders, order => order.Items)
          .BulkInsert(invoices, invoice => invoice.Items);
```