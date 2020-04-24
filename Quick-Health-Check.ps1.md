A health check script that gives a very high level view of issues with MECM and can send the critical data to a MS Teams Channel via webhook connector. It also displays a little more information to the console if you don't want to use it as scheduled task.

**_This script is currently being developed and is not yet available_**

## Variables
* `$TeamsChannelWebhook` defines the channel to send the message to
* `$SUMinCompliance` defines the minimum compliance percentage
* `$SUComplianceSched` how far past the deadline should the compliance failure be displayed
* `$MessageTitle` what do you want the message to be called
* `$ScriptDebug` pretty strait forward

## Setup
* Service Account
* [https://docs.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/add-incoming-webhook](Set up incoming Webhook (MS Docs))