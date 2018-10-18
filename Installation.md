# Features Overview
StifleR is designed to provide two main enhancements to Enterprise-wide Content Distribution.
* To greatly reduce the volume of WAN traffic transferred from content servers to remote client systems by using Microsoft Peer to Peer technology.
* To provide granular monitoring and control over the volume of WAN (and LAN) traffic, and provide administrators with the ability to optimize network utilization and effectively control bandwidth usage.

Installation
Order of Installation
For a typical StifleR implementation the order in which you should deploy and configure each
component of the system is as follows:-
Enable and Configure your Microsoft P2P infrastructure
A successful StifleR deployment relies on a correctly installed and configured Microsoft P2P
infrastructure. This is beyond the scope of this document but, as usual, there’s a lot of useful
information and links on the 2PintSoftware.com website to help in this regard.
Deploy 2Pint Microsoft P2P Reporting (Optional)
2Pint Microsoft P2P Reporting assists a StifleR implementation (and administrators generally) in
many ways. Although optional, it is recommended, at least in the early stages of the project that you
use this tool to give you visability of what is happening during your implementation and to check the
health of your Microsoft P2P environment.
2Pint Microsoft P2P Reporting will:
• Confirm and help to maximize P2P Caching effectiveness.
• Report on ‘Before and After’ stats
Install StifleR Server(s)
• Deploy Rules for your environment
• Install StifleR on a server and configure dashboards
Deploy StifleR Clients
• Install Client in Service mode
• Check configuration
• Enable debug logging if required
• Plan ongoing configuration
Configure Subnet Parameters
• Configure Target Bandwidth
• Configure Subnet Description
• Configure Delivery Optimization

StifleR Server Installation
Manual Server Installation
The easiest way is to install the server manually using the MSI. The server supports silent
installation if needed, but typically you only need to run the installation on a single occasion so
automation is not usually required.
Pre-Requisites
• Requires .Net 4.6.2 to be installed on the server.
• If you want to use the same server to host the dashboards - install IIS as well.
• If you wish to use a Custom App Pool in IIS – create that beforehand
• Installation account must have Administrator rights(or run the MSI Installer elevated)
• Ensure you have the License.cab available for the installer to access.
• Firewall – open ports 1414 (Client comms) and 9000 (Dashboard comms) Inbound for TCP
traffic
Configure the StifleR Rules XML
The StifleR client will check through its queue of active downloads (both BITS and DO) and will
prioritize them according to a locally held XML configuration file containing a set of rules that are
configured centrally by the administrator and automatically distributed to clients.
This file contains a simple rule set that defines the content download jobs and the priority that the
administrator has assigned to each job type. See the StifleR rules definition guide for more details on
how to create and configure the rules file. You can use the default rules included with this document
for the purposes of testing.
The clients will download the rules definition XML from a configured URL. This URL must be created,
and for the purposes of testing we will assume that it is on the same server as StifleR itself.
Place the stiflerulez.xml in the following folder on the StifleR server:
C:\ProgramData\2Pint Software\StifleR\Rules
Create a Virtual folder in IIS
From an elevated PowerShell prompt, execute the following command:
New-WebVirtualDirectory -Site "Default Web Site" -Name StiflerRules -
PhysicalPath “C:\ProgramData\2Pint Software\StifleR\Rules”
This command will create a virtual folder which you will then use during the StifleR client install to
configure the clients to automatically update their rules definition. The URL will be:
http://yourserverfqdn/StiflerRules/stiflerulez.xml
Note: If you do not configure your own internal rules definition file, the clients will default to use on which
is stored on the 2Pint website. So, if your clients do NOT have internet access, and you wish to use autorules
updating then you should configure your own as above.
We are now ready to install the StifleR server component.
Installation
From an Elevated Command prompt launch StifleR.Installer64.msi.