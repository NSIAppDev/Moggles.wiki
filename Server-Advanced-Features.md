## Advanced Features
The advanced features of Moggles requires that message queuing (provided by RabbitMQ and MassTransit) be enabled.
To enable these features:
1) Install and Configure a [RabbitMQ server](https://www.rabbitmq.com/configure.html)
2) Create a user on RabbitMQ
3) Create a Queue and give the user access
4) Configure the Messaging section in appsettings.json on the server
   ```C#
   "Messaging": {
      "UseMessaging": "true",
      "Url": "rabbitmq://messageBusUrl",
      "Username": "user",
      "Password": "password",
      "QueueName": "my_moggles_deploy_status_queue"
   }
   ```
5) Configure the Client to also use Messaging
* **.NET Framework web.config**
```C#
  <appSettings>
    <add key="Moggles.UseMessaging" value = "true" />
    <add key="Moggles.MessageBusUrl" value="rabbitmq://myMessageBusUrl" />
    <add key="Moggles.MessageBusUser" value="user" />
    <add key="Moggles.MessageBusPassword" value="password" />
    <add key="Moggles.CacheRefreshQueue" value="my_cache_refresh_queue"/>
  </appSettings>
```
* **.NET Core appsettings.json**
```C#
"Moggles": {
    "UseMessaging": "true",
    "MessageBusUrl": "rabbitmq://myMessageBusUrl",
    "MessageBusUser": "user",
    "MessageBusPassword": "password",
    "CacheRefreshQueue": "my_cache_refresh_queue"
  } 
```


### Forced Cache Refresh

### Feature Toggle/Code Availability
