# General Info
## Installation
There's no installer, just download the release, unzip it to a folder, and run the program. The example databases are attached to the release page. You'll want to download those too. Marsupial is designed for one user to access it at a time on the local computer, so running it from a shared drive or from a network share is not recommended. The program does not support multiple instances or multiple users accessing the same database.

## Networking Configuration
If you want to use the networking features of Marsupial, you will need to configure some things.
You will need configure Windows to give permission to applications to listen on port 52101.
Type the following in a command prompt (you may need to run the command prompt as administrator):

netsh http add urlacl url=http://+:52101/ user=Everyone listen=yes

You will also need to open port 52101 to inbound UDP and TCP traffic if the Windows Firewall is enabled.

## Barcode Scanner
Any barcode scanner that functions as a HID device (keyboard) and can send a 'return' or 'enter' keypress as a terminating character will work. This is the vast majority of scanners on the market. I personally use a scanner I repurposed from an old Omnicell machine, a Zebra/Symbol DS6708. It's a wired scanner that connects via USB. These are discontinued but could be bought used. A new scanner that should work would be the Zebra DS2208. These are hospital-grade scanners and something cheaper would probably be fine. 

If you already have a barcode scanner and are unsure if it will work, open a text editor and scan a barcode. If it types out the text and advances to the next line, it will work.

The MAR uses the MRN as the patient identifier when scanning a patient wristband. You can create your own patient wristbands using a free barcode generator online, copying that barcode into a Word document, and writing any other patient demographics next to it.

[[https://github.com/marsupialproject/marsupial-emr/blob/79c4567cadc9a00b2bd49fb889bcdb4f394699c2/images/wristband.jpg|alt=example-wristband]]

In this example, the barcode is coded for 556323

# Menu
## File
### Open EMR Database
Opens an EMR database file (‘.db’) containing patient charts. Once opened, a shadow copy of the database will be created and saved in the same directory with the extension ‘.marsupial’. Marsupial EMR will only edit the shadow copy, leaving the original ‘.db’ file untouched. The original EMR database (‘.db’) will be remembered and reopened the next time Marsupial EMR is run, creating a new shadow copy, and overwriting the old shadow copy. 

This allows the EMR to be easily reset between simulation groups by closing and rerunning Marsupial EMR. The original database is never altered. 

The downside to this is if Marsupial EMR is inadvertently closed during a sim, edited data will be lost when Marsupial EMR is restarted and the shadow copy is overwritten. To avoid this, rename the ‘.marsupial’ database to ‘temp.db’ and open that file to restore the EMR. After the sim is finished, reopen the original database. 

## Network
### Start Server
Starts the Marsupial EMR network server. Marsupial EMR can be controlled remotely over a network using the Marsupial Instructor companion application. This allows the instructor to enable previously disabled orders, results, and imaging during a sim. The server is disabled on startup. The server must be manually started every time Marsupial EMR is run. The IP address of the computer running Marsupial EMR must be entered in the settings menu. TCP port 52101 is used to receive data over the network. If a firewall is present, this port must be opened for Marsupial EMR to communicate with the control computer running Marsupial Instructor. The status of the server is shown in the status bar on the bottom of the Marsupial EMR window. 

### Stop Server
Stops the Marsupial EMR network server.

## Tools
### Settings
Settings can be modified that affect the operation of Marsupial EMR. Settings are stored in ‘internal.db’ and will persist across EMR databases. Marsupial EMR may need to be restarted for visual settings to take effect.<br /> <br /> 
**Network > Server IP Address**<br />
IP address of the computer running Marsupial EMR. Uses TCP port 52101 for communication. <br /> 
**Clock > Use Custom Time for Clock**<br /> 
Allows sims to have a repeatable start time. When checked, uses the custom time as the scenario start time when Marsupial EMR is run. When unchecked, uses the Windows system clock time (real time). <br /> 
**Clock > Custom Time**<br /> 
The custom scenario start time. Must be entered as 24-hour time (e.g. 15:26).<br /> 
**Tabs > Show Tab**<br /> 
Allows disabling access to tabs in the EMR. Unchecking will disable access to that tab.<br /> 
**Results > Show Ranges in Results Column**<br /> 
When checked, shows lab result ranges in a column next to the lab type.<br /> 
**Results > Show Ranges in Tooltip on Hover**<br /> 
When checked, shows the lab result range in a tool-tip popup when hovering over a lab result.<br /> 
**Flowsheet > Show WDL Definition on Tooltip Hover**<br /> 
When checked, shows the WDL Definition in a tool-tip popup when hovering over a WDL assessment row.<br /> 
**Drug Guide > Show Drug Guide Button**<br /> 
When checked, enables the drug guide button to be clicked.<br /> 
**Drug Guide > Drug Guide URL**<br /> 
The URL to be opened when the drug guide button is clicked. This can be a web address (e.g. [www.drugs.com](http://www.drugs.com/)) or the path to a file (e.g. C:\drugguide.html)<br /> 
### Reset Clock
If the custom time is enabled, resets the scenario clock to the custom time.