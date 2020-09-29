Different information is logged in [Application Insights](https://docs.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview).  
An instrumentation key will need to be provided in the application configuration file (if the instrumentation key is not provided logging is disabled).

#### **.NET Framework**  
web.config
```C#
<add key="Moggles.ApplicationInsightsInstrumentationKey" value="myInstrumentationKey"/>
```

#### **.NET Core**  
appsettings.json
```C#
"Moggles": {
    "ApplicationInsightsInstrumentationKey": "myInstrumentationKey"
} 
```

__________________________________

  
Exceptions logged| Events logged
--- | --- 
The API call that retrieves the Feature Toggles fails | When the cache entries are successfully refreshed 
When the Feature Toggles are not available (both cache entries are empty) | When a force cache refresh event was handled 
When detecting the deployed Feature Toggles and one of the assemblies it searches in could not be loaded | 


### Custom Logging

If Application Insights is not an available option or you want to log to another location:
* Provide an implementation for [IMogglesLoggingService](https://github.com/NSIAppDev/MogglesClient/blob/master/MogglesClient/PublicInterface/IMogglesLoggingService.cs)
```C# 
    public class CustomLoggingService : IMogglesLoggingService
    {
        public void TrackEvent(string eventName, string application, string environment)
        {
            throw new NotImplementedException();
        }

        public void TrackException(Exception ex, string application, string environment)
        {
            throw new NotImplementedException();
        }

        public void TrackException(Exception ex, string customMessage, string application, string environment)
        {
            throw new NotImplementedException();
        }
    }
```
* Call overload of _ConfigureAndStartClient_:  
```C# 
Moggles.ConfigureAndStartClient(loggingService: new CustomLoggingService());
```