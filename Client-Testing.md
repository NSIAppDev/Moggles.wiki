In order to mock the feature toggle values in your tests, ```Moggles.ConfigureForTestingMode()``` will have to be called before each test and a key will need to be added in the tests configuration file (*TestingMode*) together with the feature toggle value.

* **NET. Framework**  
  ```C#
  Moggles.ConfigureForTestingMode();
  ```
  
  In configuration file:  
  web.config
  ```C#
    <add key="Moggles.TestingMode" value="true" />
    <add key="Moggles.TestFeatureToggle" value="true" />
  ```  
  In this case ```TestFeatureToggle``` will have the same value in all tests.  
   
  or
   
  ```C#
  ConfigurationManager.AppSettings["Moggles.TestingMode"] = "true";
  ConfigurationManager.AppSettings["Moggles.TestFeatureToggle"] = "true";
  ```  
  This option can be used to set ```TestFeatureToggle``` with different values in each test.

* **NET. Core**  
  ```C#
   var configuration = new ConfigurationBuilder()
       .AddJsonFile("testConfig.json")
       .Build();  
   Moggles.ConfigureForTestingMode(configuration);
   ```
 
   In configuration file:  
   appsettings.json
   ```C#
   "Moggles": {
     "TestingMode": "true",
     "TestFeatureToggle":  "true" 
   } 
   ```
   In this case ```TestFeatureToggle``` will have the same value in all tests.  
   
   or 
   
   ```C#
   configuration["Moggles:TestingMode"] = "true";
   configuration["Moggles:TestFeatureToggle"] = "true";
   ```
   
   This option can be used to set ```TestFeatureToggle``` with different values in each test.