## Setup  
#### Running/Building the Application:     
* Requirements:
   * Visual Studio
   * .Net Core 2.2
   * Node.js
   * Webpack ```npm install --save-dev webpack```
* Clone respository
* Run ```npm install``` from the project directory (where package.json is located).    
* Create Database in SQL Server
* Add the [configuration keys](#Configuration-keys) in appsettings.json.
* Update the database with ```dotnet ef database update```
* Run ```npm run dev-full``` from the project directory (where package.json is located).   
* Build for deployment or Run in Debug (F5)

    
#### **Deploying the Application:**  
The application needs to be deployed on a web server (for example [IIS](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/iis/?view=aspnetcore-2.2)), built in ```Release``` mode.  

#### **Configuration Keys**   
 * Database connection string (Required)
   The application uses a Microsoft SQL Server database created with the Code First approach.
   ```C#
   "ConnectionStrings": {
      "FeatureTogglesConnection": "Server=ServerName;Database=Moggles;Integrated Security=true;Application Name=Moggles"
   }
   ```  
 * Custom roles (Required)
   The application uses by default windows authentication (**form based authentication is not implemented**) with role based authorization. This part can be removed by removing the ```ConfigureAuthServices``` method from ```Startup``` and the authorize policy from the ```HomeController```, resulting in anonymous authentication. 
   ```C#
   "CustomRoles": {
      "Admins": "MY_DOMAIN\myAdminGroup_Or_UserName"
   }
   ```
 * Messaging (Optional)
   ```C#
   "Messaging": {
      "UseMessaging": "true",
      "Url": "rabbitmq://messageBusUrl",
      "Username": "user",
      "Password": "password",
      "QueueName": "my_moggles_deploy_status_queue"
   }
   ```
   If ```UseMessaging``` is set to false (default) the messaging features will not be available.

 * Application insights instrumentation key (Optional)
   ```C#
   "ApplicationInsights": {
      "InstrumentationKey": "myInstrumentationKey"
   }
   ```  


#### Tests  
* Running the unit tests and API tests don't require any additional setup.  
* Running the UI tests:  
  Run ```npm install``` from the project directory (where package.json is located).    
  * Mocha tests  
    Run ```npm run test``` from the project directory (where package.json is located).   
  * Jest tests  
    Run ```npm run test-j``` from the project directory (where package.json is located).   


#### Troubleshooting  
If ```InvalidOperationException: No authenticationScheme was specified, and there was no DefaultChallengeScheme found.``` exception is thrown when running the application: right click on Moggles project -> Properties -> Debug -> check 'Enable Windows Authentication'.  