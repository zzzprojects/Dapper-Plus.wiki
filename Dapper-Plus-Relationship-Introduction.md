In our example, you often see us chaining multiples action without specifying the relation parent/child.
```csharp
connection.BulkInsert(order, order => order.Invoice);

connection.BulkInsert(orderTransaction)
          .ThenBulkInsert(transaction => transaction.order);
```