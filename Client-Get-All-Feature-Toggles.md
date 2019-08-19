### Get all Feature Toggles  

If you have a need to get all the values of the Feature Toggles at once, without making multiple calls or use multiple IF statements, you will want to to use the method ```GetAllFeatureToggles()```.  This will return a complete list of the cached Feature Toggles.   This method is helpful if you want to pass values to a JS framework or other client interface without exposing the Moggles Server to the public.  

Details about the class that is returned can be found [here](https://github.com/NSIAppDev/MogglesClient/blob/master/MogglesClient/PublicInterface/FeatureToggle.cs).

Before you can use the method, you will need to setup dependency injection or register a service with the client instance of Moggles.
  
#### **.NET Framework**  
    
 Global.asax  
```C#
using Autofac;  
using MogglesClient.PublicInterface;  
      
public void Application_Start()
{
   Moggles mogglesClient = Moggles.ConfigureAndStartClient();
   DependencyInjectionContainer.RegisterInstance(mogglesClient);
}
```  

#### **.NET Core**  
    
The **IConfiguration** object will have to be passed to the method.  
      
Startup.cs  
```C#
using Microsoft.Extensions.DependencyInjection.Extensions;  
using MogglesClient.PublicInterface;  
      
public void ConfigureServices(IServiceCollection services)
{
    Moggles mogglesClient = Moggles.ConfigureAndStartClient(Configuration);
    services.TryAddSingleton(mogglesClient);
}
```  

In controller:  

```C#
using MogglesClient.PublicInterface;  
    
public FeatureToggleController(Moggles mogglesClient)
{
   _mogglesClient = mogglesClient;
}

...

_mogglesClient.GetAllToggles();
```


