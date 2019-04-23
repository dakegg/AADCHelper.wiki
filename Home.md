
I've created the AADHelper PowerShell module to hopefully make AAD Connect sync rule migration a little easier, it consists of 3 functions that I've built for the purposes of reporting and converting sync rule exports to work on other servers.

Get-DisabledRules - returns all rules on the primary sync server that you need to disable on the staging server to stay consistent.

Get-CustomRules - returns a list of all custom rules, you can use this to compare the primary and staging server once the rules have been copied between servers.

Import-CustomRules - parses an input file consisting of exported rules from the primary server, prompts for a connector (if there is only 1 AD connector it chooses it automatically) and creates an updated version of the file that can be used to import your custom rules.

To install this module, download the ZIP file and extract to the $pshome:Modules folder.

1) Open a PowerShell cmd prompt

2) Change to the $pshome directory (cd $pshome)

3) Change to the Modules directory (cd Modules)

4) Create a new folder named AADCHelper (md AADCHelper)

Once you've created the folder, extract the ZIP contents to the folder.  The result should be shown above.

Import-Module AADHelper will load the associated functions....

The blog which outlines the detailed use of these cmdlets can be found here
