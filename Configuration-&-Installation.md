  # 
Installing RavenSMS is divided into two steps:

### 1- Client setup:
the first step is to prepare your client device, you will need to have an Android phone with a SIM card then you need to install the RavenSMS app on it.  
the APK file of the app can be found on the [releases page](https://github.com/YoussefSell/RavenSMS/releases)

once the app is installed we can move to the second step.

### 2- Server setup:
now in your ASP core project install RavenSMS `Install-Package RavenSMS`.  
**NOTE**: _RavenSMS is built on .NET 6, so your project needs to be at least targeting .NET 6 or above._

after installing the package add RavenSMS in the services configuration
```csharp
builder.Services
    .AddRavenSMS(config =>
    {
        config.UseInMemoryQueue();
        config.UseInMemoryStores();
    });
```
and in your app pipline endpoints configuration add RavenSMS Hub
```csharp
app.MapRavenSmsHub();
```
a complete example of the configuration can be found on the [sample app](https://github.com/YoussefSell/RavenSMS/blob/master/samples/RavenSMS.Samples.AspCore/Program.cs).

now that we have everything installed and configured let's connect your client (phone) with the server.

### 3- Connect Client to Server:

now start your ASP core project and follow this steps:

1. first navigate to `/RavenSMS/Clients`, here you will see a client already added for you by default.
2. click on the *Setup* action.
3. you will be redirected to the client setup page and a QR code will be presented to you.
4. open the app on your phone and on the Servers page click on the + button
5. now click on *START SCANNING* (the camera permission is required), and scan the QR code.
6. done, your phone should now be connected to your server.

**Note**: _when you run your ASP core project it will be served on localhost, which is not accessible to the internet it is only on your machine. in order to be able to connect your phone to a localhost server, you need to use a reverse proxy like [Ngrok](https://ngrok.com/)._

