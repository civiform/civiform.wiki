Note: Our support for deploying with Azure is currently deprecated. This page contains information related to supporting Azure that we want to keep around for when we need to implement support again.

From `Technology-overview.md`:
## Azure Infra

### Azure App Service

For the Azure deployment of CiviForm, we have opted to use [Azure App Service](https://azure.microsoft.com/en-us/services/app-service/#overview). We decided that App Service would be the best choice because it has a lot of out-of-the-box functionality for maintaining and scaling apps that makes it easier to use. Azure App Service handles a lot of the work of managing the production environment for developers behind the scenes and lets developers focus on building their application. An example of this is that Azure App Services has a built-in load balancer. The downside is that this approach offers less flexibility. It’s much less customizable than other services, but that doesn’t feel as important for this use case.
