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

So now if you have multiple servers you can know each one is, like Dev Server, Staging Server etc.
