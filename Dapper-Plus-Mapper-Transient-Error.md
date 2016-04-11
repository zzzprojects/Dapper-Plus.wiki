**_Library Under Construction (Available at the end of April)_**

Dapper **transient** method allow to configure transient options.

| Name          | Description |
| :------------ | :-----------|
| RetryCount    | Set the number of retries when a transient error occurs. |
| RetryInterval | Set the interval to wait before performing a retry when a transient error occurs. |

## RetryCount
Set the number of retries when a transient error occurs.

### Example
Configure the order entity to retry 3 times if a transient error occurs.

```csharp
DapperPlusManager.Entity<Order>().RetryCount(3);

connection.BulkInsert(orders);
```

## RetryInterval
Set the interval to wait before performing a retry when a transient error occurs.

### Example
Configure the order entity to wait 1 second (1000 milliseconds) before retrying if a transient error occurs.

```csharp
DapperPlusManager.Entity<Order>().RetryCount(3).RetryInterval(1000);

connection.BulkInsert(orders);
```

## Provider Supported
- SQL Server
- SQL Azure