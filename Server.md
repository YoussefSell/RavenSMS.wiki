RavenSMS server is just an ASP core web app with the RavenSMS package installed on it, which utilizes WebSockets to communicate to connected clients. also, it provides a centralized management system, where you can manage your connected clients, see statistics, and the sending history of messages, Through a custom [dashboard](https://github.com/YoussefSell/RavenSMS/wiki/Dashboard).

## Configuration
the entire configuration of the server is done through the AddRavenSMS() action.  

### Custom server identifier
you can specify a custom Id and name for your server so that if your client is connected to multiple servers you can distinguish each server from the other.
```csharp
builder.Services
    .AddRavenSMS(config =>
    {
        // to set a custom id
        config.SetServerId("srv_myserver");

        // to set a custom name
        config.SetServerName("My Server");
    });
```
then in your client, you can see the server name and id  
![ravensms demo](https://github.com/YoussefSell/RavenSMS/blob/master/assets/screenshots/server_name_id_index.png)

So now if you have multiple servers You can know each one of them, like Dev Server, Staging Server, etc.

## Stores & Queues
RavenSMS requires a store to persist the client's configuration and messages sending history, and a queue to process messages and events.  
by default when you install RavenSMS you get a default InMemory Store and Queue.
```csharp
builder.Services
    .AddRavenSMS(config =>
    {
        config.UseInMemoryQueue();
        config.UseInMemoryStores();
    });
```
the call to `UseInMemoryQueue()` and `UseInMemoryStores()` configure RavenSMS to use the InMemory implementation of the Store and Queue, while this approach is great when you playing around, you will lose all your data once the server is shutdown.

to fix this issue we have introduced multiple implementations for the stores and queues.

### EntityFramework Stores
if you are using EF core in your project you can integrate it with Raven SMS to allow it to persist its data through EF core.  
for more details check out the [Stores page](https://github.com/YoussefSell/RavenSMS/wiki/Stores)

### Hangfire Queue
also if you are using Hangfire in your project you can use it as the Queue manager for RavenSMS.  
for more details check out the [Queues page](https://github.com/YoussefSell/RavenSMS/wiki/Queues)

### Coravel Queue
also if you are using Coravel in your project you can use it as the Queue manager for RavenSMS.  
for more details check out the [Queuespage](https://github.com/YoussefSell/RavenSMS/wiki/Queues)

