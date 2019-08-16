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
