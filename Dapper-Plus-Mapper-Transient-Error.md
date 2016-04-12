**_Library Under Construction (Available at the end of April)_**

Dapper Plus **Mapper** method allow configuring transient options.

| Name          | Description |
| :------------ | :-----------|
| RetryCount    | Set the number of retries when a transient error occurs. |
| RetryInterval | Set the interval to wait before performing a retry when a transient error occurs. |

## RetryCount
Set the number of retries when a transient error occurs.

### Example
Configure the order entity to retry three times if a transient error occurs.

```csharp
DapperPlusManager.Entity<Order>().RetryCount(3);

connection.BulkInsert(orders);
```

## RetryInterval
Set the interval to wait before performing a retry when a transient error occurs.

### Example
Configure the order entity to wait for 1 second (1000 milliseconds) before retrying if a transient error occurs.

```csharp
DapperPlusManager.Entity<Order>().RetryCount(3).RetryInterval(1000);

connection.BulkInsert(orders);
```

## Provider Supported
- SQL Server
- SQL Azure