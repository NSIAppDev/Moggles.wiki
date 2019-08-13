The client code released as a [Nuget Package](https://www.nuget.org/packages/MogglesClient/).

The client should be installed in the applications the feature toggles are used (ASP.NET and .NET Core are both supported).

Retrieves feature toggles from source ([Moggles](https://github.com/NSIAppDev/Moggles/wiki/Server) or other application respecting the [contract](https://github.com/NSIAppDev/MogglesClient/blob/master/MogglesClient/PublicInterface/FeatureToggle.cs)) and caches them in the application (where the package is installed) at a configurable period of time.


