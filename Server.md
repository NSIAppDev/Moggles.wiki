## Server
The Applications exists as two parts, a Server and a Client.  There is one server setup, while there are multiple clients.
In this section, we will be discussing the setup and usage of the server.

The server consists of a .NET application, running under IIS with a MS SQL database for storage.  It provides a web interface to add applications, environments and flags.  It also allows you to manipulate those flags.  Optionally, the server works with a RabbitMQ setup to provide enhanced features such as flag availability and forced updates.

## Technologies used  
* ASP.NET Core, Microsoft SQL Server, MassTransit, RabbitMQ, Vue.js.