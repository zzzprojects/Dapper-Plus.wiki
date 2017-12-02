# Documentation moved [here](http://dapper-plus.net/also-bulk-insert)

The Dapper Plus **AlsoBulkInsert** method allow to **INSERT** entities in a database table or a view using a lambda expression.

The lambda expression use the entity or the IEnumerable&lt;TEntity&gt; from the last **Bulk[Action]** or **ThenBulk[Action]** chained method. (The action can be an insert, update, delete or merge operation).

## Dapper Plus - Also Bulk Insert with "One to One" Relation
The Dapper Plus **AlsoBulkInsert** method allow inserting a related item with a "One to One" relation.

### Example
Insert an order and also the related invoice.
```csharp
connection.BulkInsert(order)
          .AlsoBulkInsert(order => order.Invoice);
```

Insert a list of orders and also the related invoice to every order.
```csharp
connection.BulkInsert(orders)
          .AlsoBulkInsert(order => order.Invoice);
```

## Dapper Plus - Also Bulk Insert with "One to Many" Relation
The Dapper Plus **AlsoBulkInsert** method allow inserting related items with a "One to Many" relation.

### Example
Insert an order and also all related items.
```csharp
connection.BulkInsert(order)
          .AlsoBulkInsert(order => order.Items);
```

Insert a list of orders and also all related items to every order.
```csharp
connection.BulkInsert(orders);
          .AlsoBulkInsert(order => order.Items);
```

## Dapper - Also Bulk Insert and Mixed Relation
The Dapper Plus **AlsoBulkInsert** method allow inserting related item(s) with any relation.

### Example
Insert an order, also all related items and also the related invoice.
```csharp
connection.BulkInsert(order)
          .AlsoBulkInsert(order => order.Items, order => order.Invoice);
```

Insert a list of orders, also all related items to every order and also the related invoice to every order.
```csharp
connection.BulkInsert(orders)
          .AlsoBulkInsert(order => order.Items, order => order.Invoice);
```

## Dapper Plus - Also Bulk Insert Chain Action
The Dapper Plus **AlsoBulkInsert** method allow chaining multiple bulk action methods.

### Example
Insert an order and also all related items. Insert an invoice and also all related invoice items.
```csharp
connection.BulkInsert(order)
          .AlsoBulkInsert(order => order.Items)
          .BulkInsert(invoice)
          .AlsoBulkInsert(invoice => invoice.Items);
```

Insert a list of orders and also all related items to every order. Insert a list of invoices and also all related items to every invoice.
```csharp
connection.BulkInsert(orders)
          .AlsoBulkInsert(order => order.Items)
          .BulkInsert(invoices)
          .AlsoBulkInsert(invoice => invoice.Items);
```