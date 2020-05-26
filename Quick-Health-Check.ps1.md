A health check script that gives a very high level view of issues with MECM and can send the critical data to a MS Teams Channel via webhook connector. It also displays a little more information to the console if you don't want to use it as scheduled task.

**NOTE:** If a deployment doesn't meet the compliance threshold percentage (`$SUMinCompliance`), but also does not meet the minimum compliance schedule (`$SUComplianceSched`), the details will not display in the Teams message.  This is to help keep the information as relevant as possible.  All of the deployments are shown in the powershell console.  Negative values show the number of days until the compliance window.

## Monitored Functionality
* Active Alerts
* Configuration Manager Updates
* Software Update Point Sync Status
* Software Update Deployment summarization
* Client Health

## Variables
* `$TeamsChannelWebhook` defines the channel to send the message to
* `$SUMinCompliance` defines the minimum compliance percentage
* `$SUComplianceSched` how far past the deadline should the compliance failure be displayed
* `$MaxSummarizationMinutes` how old are summaries allowed to be before the script will force summarization.
* `$MessageTitle` what do you want the message to be called
* `$ScriptDebug` pretty straight forward.  Debug output in 
* `$SiteCode` the site code of your primary site.  This is required if you're going to run on a schedule.
* `$ProviderMachineName` the name of your primary site server.  This is required if you're going to run on a schedule.
* `$SUPSyncSChedule` how many days is allowed to pass before the script calls out a last sync time error.  Default value is 2

## Data Lists and Arrays
* `$SupportedOSs` provide the list of supported operating systems
* `$IgnoreDevices` ignore the devices that cannot have a compliance state
* `$CMErrorTranslation` some of the alerts have terrible alert names and this gives the ability to force them to be better
* `$CMErrorParam1` some of the alerts have better information in the first error param

## Setup
* RunAs Account - If you're going to schedule this to run as a recurring task, the service account used will need at least Read-Only Analyst access to the entire scope.  
* [ Set up incoming Webhook (MS Docs) ]( https://docs.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/add-incoming-webhook )

**Teams in Dark Mode**

![Teams Example](https://raw.githubusercontent.com/wiki/Josh-Duncan/MEM_MECM/Quick-Health-Check-Files/Quick-Health-Check-Teams1.png)![PowerShell Example](https://raw.githubusercontent.com/wiki/Josh-Duncan/MEM_MECM/Quick-Health-Check-Files/Quick-Health-Check-Teams2.png)

**PowerShell Output**

![PowerShell Example](https://raw.githubusercontent.com/wiki/Josh-Duncan/MEM_MECM/Quick-Health-Check-Files/Quick-Health-Check-PowerShell1.png)![PowerShell Example](https://raw.githubusercontent.com/wiki/Josh-Duncan/MEM_MECM/Quick-Health-Check-Files/Quick-Health-Check-PowerShell2.png)