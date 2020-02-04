## Roadmap
We have LOTS of ideas about where the application could go, but not enough time.  If you feel inspired to add new features, you may want to start with one of these (listed in no particular order)

1) Authentication Model
    * Make authentication optional
    * Allow for multiple groups to be listed
    * Add support for other models (forms, OAuth...)
3) Support Generic Queues
   * We are currently strongly coupled to RabbitMQ
   * Use Mass Transit to abstract from the Queue logic
   * Support RabbitMQ and Azure Queues or others
4) Create Main page or Dashboard
   * We logging into the server, don't default to the first app, show something else
5) Tools Menu
   * Remove to Settings, or use Gear Icon
   * Move "New Application" (global option) into "Select Application" dropdown as "New..." option
7) Cross Application/Global Hierarchy
   * Tie multiple Feature Toggles together, even across applications 
8) Add client support for other sources
   * The client could be used without the server if we supported web.config, SQL or flat file
   * However, there are many other packages that do this better
9) Support other types of logging (Log4Net) or make logging customizable.
11) Replace Vue with Blazor Server Side pages
12) Create an APIs to get details (toggle status of each environment) by work item.