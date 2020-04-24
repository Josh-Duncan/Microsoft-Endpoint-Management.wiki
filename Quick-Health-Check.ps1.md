A health check script that gives a very high level view of issues with MECM and can send the data to a MS Teams Channel via webhook connector.

This script is currently being developed.

## Variables
* `$TeamsChannelWebhook` defines the channel to send the message to
* `$SUMinCompliance` defines the minimum compliance percentage
* `$SUComplianceSched` how far past the deadline should the compliance failure be displayed
* `$MessageTitle` what do you want the message to be called
* `$ScriptDebug` pretty strait forward
