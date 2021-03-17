## What it does:
This scripts takes the CIDR formatted list that you can get from a networking team and allows you to create boundaries in Configuration Manager.

## Variables:
* `$Boundaries` - This is the path to, and name of the csv formatted file that contains the information

## Required Files:
* `Boundary_List.csv` - formatted as `Name,Comment,IP Subnet`. Example: `Seattle Office Wireless,VLAN 12,10.0.2.0/24` 


## Log Files:
There are no log files for this script.

## NOTE:
* This script must be run from a PowerShell ISE or command window that already had the MECM functions loaded.