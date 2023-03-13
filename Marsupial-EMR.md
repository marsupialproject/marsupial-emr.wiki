# Menu
## File
File > Open EMR Database
Opens an EMR database file (‘.db’) containing patient charts. Once opened, a shadow copy of the database will be created and saved in the same directory with the extension ‘.marsupial’. Marsupial EMR will only edit the shadow copy, leaving the original ‘.db’ file untouched. The original EMR database (‘.db’) will be remembered and reopened the next time Marsupial EMR is run, creating a new shadow copy, and overwriting the old shadow copy. 
This allows the EMR to be easily reset between simulation groups by closing and rerunning Marsupial EMR. The original database is never altered. 
The downside to this is if Marsupial EMR is inadvertently closed during a sim, edited data will be lost when Marsupial EMR is restarted and the shadow copy is overwritten. To avoid this, rename the ‘.marsupial’ database to ‘temp.db’ and open that file to restore the EMR. After the sim is finished, reopen the original database. 

## Network
Network > Start Server
Starts the Marsupial EMR network server. Marsupial EMR can be controlled remotely over a network using the Marsupial Instructor companion application. This allows the instructor to enable previously disabled orders, results, and imaging during a sim. The server is disabled on startup. The server must be manually started every time Marsupial EMR is run. The IP address of the computer running Marsupial EMR must be entered in the settings menu. TCP port 52101 is used to receive data over the network. If a firewall is present, this port must be opened for Marsupial EMR to communicate with the control computer running Marsupial Instructor. The status of the server is shown in the status bar on the bottom of the Marsupial EMR window. 
Network > Stop Server
Stops the Marsupial EMR network server.

## Tools
Tools > Settings
Settings can be modified that affect the operation of Marsupial EMR. Settings are stored in ‘internal.db’ and will persist across EMR databases. Marsupial EMR may need to be restarted for visual settings to take effect.
Tools > Settings > Network > Server IP Address
IP address of the computer running Marsupial EMR. Uses TCP port 52101 for communication. 
Tools > Settings > Clock > Use Custom Time for Clock
Allows sims to have a repeatable start time. When checked, uses the custom time as the scenario start time when Marsupial EMR is run. When unchecked, uses the Windows system clock time (real time). 
Tools > Settings > Clock > Custom Time
The custom scenario start time. Must be entered as 24-hour time (e.g. 15:26).
Tools > Settings > Tabs > Show Tab
Allows disabling access to tabs in the EMR. Unchecking will disable access to that tab.
Tools > Settings > Results > Show Ranges in Results Column
When checked, shows lab result ranges in a column next to the lab type.
Tools > Settings > Results > Show Ranges in Tooltip on Hover
When checked, shows the lab result range in a tool-tip popup when hovering over a lab result.
Tools > Settings > Flowsheet > Show WDL Definition on Tooltip Hover
When checked, shows the WDL Definition in a tool-tip popup when hovering over a WDL assessment row.
Tools > Settings > Drug Guide > Show Drug Guide Button
When checked, enables the drug guide button to be clicked.
Tools > Settings > Drug Guide > Drug Guide URL
The URL to be opened when the drug guide button is clicked. This can be a web address (e.g. [www.drugs.com](http://www.drugs.com/)) or the path to a file (e.g. C:\drugguide.html)
Tools > Reset Clock
If the custom time is enabled, resets the scenario clock to the custom time.