There are certain default values MogglesClient uses that can be configured:

### API call timeout period

The call that retrieves the feature toggle has a default timeout value of 30s.
The value can be configured by adding a new key in the configuration file.


#### **.NET Framework**
```C#
<add key="Moggles.RequestTimeout" value="50"/>
```

#### **.NET Core**
```C#
"Moggles": {
    "RequestTimeout":  "30"
} 
```