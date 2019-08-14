The client code released as a [Nuget Package](https://www.nuget.org/packages/MogglesClient/).

The client should be installed in the applications the feature toggles are used (ASP.NET and .NET Core are both supported).

Retrieves feature toggles from source ([Moggles](https://github.com/NSIAppDev/Moggles/wiki/Server) or other application respecting the [contract](https://github.com/NSIAppDev/MogglesClient/blob/master/MogglesClient/PublicInterface/FeatureToggle.cs)) and caches them in the application (where the package is installed) at a configurable period of time.

The feature toggles are saved in the application cache and are **refreshed hourly**. 
Feature toggles are saved in two cache entries, an expiring one and a persistent one. 
  * If the call that retrieves the toggles fails, the persistent cache will hold the previous feature toggles values that are going to be used and the call will be retried every 3 minutes until successful.
  * If none of the cache entries are available, the default toggle value is **false** and an exception is logged in [Application Insights](#logging).


