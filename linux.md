## List All Loaded Services 
### The command to list all services that systemd has loaded into memory (whether active, inactive, failed, etc.) is: 

``` systemctl list-units --type=service --all ```
### The output includes columns for UNIT, LOAD, ACTIVE, SUB (sub-state), and a DESCRIPTION. 

## Filter Services by Status
### You can filter the list to show services in specific states: 
### Running Services:
 
``` systemctl list-units --type=service --state=running ```

## This shows services with an ACTIVE state of active and a SUB state of running.
### Active Services (running, exited, or waiting):
 
``` systemctl list-units --type=service --state=active ```
