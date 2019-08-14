There are certain default values MogglesClient uses that can be configured.

### **Caching time**

The feature toggles are saved in the application cache and are **refreshed hourly**. The period of time in which the feature toggles are refreshed is configurable by adding a new key in the application configuration file.

#### **.NET Framework**  
web.config
```C#
<add key="Moggles.CachingTime" value="3600"/>
```

#### **.NET Core**  
appsettings.json
```C#
"Moggles": {
    "CachingTime": "3600"
} 
```
____________________________________

### API call timeout period

The call that retrieves the feature toggle has a default timeout value of 30s.
The value can be configured by adding a new key in the configuration file.


#### **.NET Framework**  
web.config
```C#
<add key="Moggles.RequestTimeout" value="30"/>
```

#### **.NET Core**  
appsettings.json
```C#
"Moggles": {
    "RequestTimeout":  "30"
} 
```

