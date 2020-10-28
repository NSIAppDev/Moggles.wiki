## SSIS support

### Create Variables
Create Package Variables for:
* FTEnvName [String] (contains the Environment Name)
* FTAppName [String] (contains the Application Name)
* FTBaseURL [String] (contains the Base URL)
* FTURL [String]
     * This should have the expression as:  `@[User::FTBaseURL] + "/api/FeatureToggles/getApplicationFeatureToggles?Environment=" + @[User::FTEnvName] + "&applicationName=" + @[User::FTAppName]`

**Note:** these are Case Sensitive

Next, Create User Variables for each Feature Toggle that you wish to access in your code.  The name should match exactly. Each Variable should be setup as a Boolean.

### Read Feature Toggles, Set Variables
* Create a Script Task called "Get Feature Toggles" (this should be your first task in your flow)
* Edit the Task
* For ReadOnlyVariables, select `User::FTUrl`
* For ReadWriteVariables, select any other feature flag variable you wish to set
![Script Task](https://raw.githubusercontent.com/NSIAppDev/Moggles/master/MogglesImages/SSISScriptTask.PNG)

Next, edit the Script, modify ScriptMain.cs by adding the following code
This will:
* Create an http client
* Access the API endpoint
* Read and parse the JSON
* Set any matching variables

First, add a reference to `System.Web.Extensions`

Then change the using statements to:
```C#
using System;
using System.Net;
using System.IO;
using System.Web.Script.Serialization;
```

The replace the existing `Main()` with this and the following code
```C#
public void Main()
{
	string wUrl = Dts.Variables["User::FTUrl"].Value.ToString();
	FeatureToggles[] featureToggles = GetFeatureToggles(wUrl);
	foreach (FeatureToggles featureToggle in featureToggles)
	{
		if (Dts.Variables["User::" + featureToggle.FeatureToggleName] != null)
		{
			Dts.Variables["User::" + featureToggle.FeatureToggleName].Value = featureToggle.IsEnabled;
		}
	}

	Dts.TaskResult = (int)ScriptResults.Success;
}

private FeatureToggles[] GetFeatureToggles(string wUrl)
{

	HttpWebRequest httpWReq = (HttpWebRequest)WebRequest.Create(wUrl);
	HttpWebResponse httpWResp = (HttpWebResponse)httpWReq.GetResponse();
	FeatureToggles[] jsonResponse = null;

	try
	{
		//Test the connection
		if (httpWResp.StatusCode == HttpStatusCode.OK)
		{

			Stream responseStream = httpWResp.GetResponseStream();
			string jsonString = null;

			//Set jsonString using a stream reader
			using (StreamReader reader = new StreamReader(responseStream))
			{
				jsonString = reader.ReadToEnd().Replace("\\", "");
				reader.Close();
			}

			//Deserialize our JSON
			JavaScriptSerializer sr = new JavaScriptSerializer();
			//JSON string comes in with a leading and trailing " that need to be removed for parsing to work correctly
			//The JSON here is serialized weird, normally you would not need this trim
			jsonResponse = sr.Deserialize<FeatureToggles[]>(jsonString.Trim('"'));
		}
		//Output connection error message
		else
		{
			Dts.TaskResult = (int)ScriptResults.Failure;
		}
	}
	//Output JSON parsing error
	catch (Exception e)
	{
		Dts.TaskResult = (int)ScriptResults.Failure;
	}
	return jsonResponse;

}

//Class to hold our work group metrics
class FeatureToggles
{
	public string FeatureToggleName { get; set; }
	public bool IsEnabled { get; set; }
}
```

### Use Feature Toggles
Once the Feature Toggles are set, you can use them by attaching an expression to the Constraint.
Assuming your SSIS package already had existing functionality setup, then create a second task for your alternate path (when the Feature Toggle has a different value).  Drag a new constraint arrow from the previous task to the new option you created.  You should now have branching options.  You will also need to drag a new constraint arrow from the new option to the successor task.

Once the constraint arrows are in place, select one of them, and in the properties window change "EvalOp" to "Expression".  Click off the constraint (this saves it), then select it again to edit the properties.  In the "Expression" field, use something like `@[User::TestFeatureToggle] == true` where the variable name is equal to the Feature Toggle variable you created earlier.  use the value of `true` or `false` depending on you want to the logic to flow.  Repeat this process for your second option, using the same variable name, but the opposite boolean value.  This will create branching logic in your SSIS Package.  Your end result will look something like this:

![Branching Flow](https://raw.githubusercontent.com/NSIAppDev/Moggles/master/MogglesImages/SSISTaskBranch2.PNG)

An assumption is made that the inputs and outputs (contracts) will be the same for both options, but the internal logic, query or task details will be different.