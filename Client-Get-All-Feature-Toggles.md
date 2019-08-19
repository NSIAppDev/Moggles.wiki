### Get all feature toggles  

In order to get the complete list of the cached feature toggles, ```Moggles.ConfigureAndStartClient()``` will also return the configured client instance that exposes the ```GetAllFeatureToggles()``` method.  
The class returned can be found [here](https://github.com/NSIAppDev/MogglesClient/blob/master/MogglesClient/PublicInterface/FeatureToggle.cs).

For example the client instance may be registered and injected in your controller.  
The endpoint can be called by your front-end in order for the feature toggles to be used there also (no need for a separate call to your back-end for each feature toggle you want to use on the front-end):
  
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


