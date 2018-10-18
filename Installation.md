## Order of Installation
For a typical StifleR implementation the order in which you should deploy and configure each component of the system is as follows:-

### Enable and Configure your Microsoft P2P infrastructure
A successful StifleR deployment relies on a correctly installed and configured Microsoft P2P infrastructure. This is beyond the scope of this document but, as usual, there’s a lot of useful information and links on the 2PintSoftware.com website to help in this regard.

### Deploy 2Pint Microsoft P2P Reporting (Optional)
2Pint Microsoft P2P Reporting assists a StifleR implementation (and administrators generally) in many ways. Although optional, it is recommended, at least in the early stages of the project that you use this tool to give you visability of what is happening during your implementation and to check the health of your Microsoft P2P environment.

2Pint _Microsoft P2P Reporting_ will:
* Confirm and help to maximize P2P Caching effectiveness.
* Report on ‘Before and After’ stats

### Install StifleR Server(s)
* Deploy Rules for your environment
* Install StifleR on a server and configure dashboards

### Deploy StifleR Clients
* Install Client in Service mode
* Check configuration
* Enable debug logging if required
* Plan ongoing configuration

### Configure Subnet Parameters
* Configure Target Bandwidth
* Configure Subnet Description
* Configure Delivery Optimization

## StifleR Server Installation

### Manual Server Installation
The easiest way is to install the server manually using the MSI. The server supports silent installation if needed, but typically you only need to run the installation on a single occasion so automation is not usually required.

#### Pre-Requisites
* Requires .Net 4.6.2 to be installed on the server.
* If you want to use the same server to host the dashboards - install IIS as well.
* If you wish to use a Custom App Pool in IIS – create that beforehand
* Installation account must have Administrator rights(or run the MSI Installer elevated)
* Ensure you have the License.cab available for the installer to access.
* Firewall – open ports 1414 (Client comms) and 9000 (Dashboard comms) Inbound for TCP traffic

#### Configure the StifleR Rules XML
The StifleR client will check through its queue of active downloads (both BITS and DO) and will prioritize them according to a locally held XML configuration file containing a set of rules that are configured centrally by the administrator and automatically distributed to clients.  

This file contains a simple rule set that defines the content download jobs and the priority that the administrator has assigned to each job type. See the StifleR rules definition guide for more details on how to create and configure the rules file. You can use the default rules included with this document for the purposes of testing. The clients will download the rules definition XML from a configured URL. This URL must be created, and for the purposes of testing we will assume that it is on the same server as StifleR itself.  

Place the **stiflerulez.xml** in the following folder on the StifleR server:  
`C:\ProgramData\2Pint Software\StifleR\Rules`

##### Create a Virtual folder in IIS
From an elevated PowerShell prompt, execute the following command:  
`New-WebVirtualDirectory -Site "Default Web Site" -Name StiflerRules -
PhysicalPath “C:\ProgramData\2Pint Software\StifleR\Rules”`  

This command will create a virtual folder which you will then use during the StifleR client install to configure the clients to automatically update their rules definition. The URL will be:
[http://yourserverfqdn/StiflerRules/stiflerulez.xml](http://yourserverfqdn/StiflerRules/stiflerulez.xml)  

Note: If you do not configure your own internal rules definition file, the clients will default to use on which is stored on the 2Pint website. So, if your clients do NOT have internet access, and you wish to use autorules updating then you should configure your own as above.  

We are now ready to install the StifleR server component.  

##### Installation
From an Elevated Command prompt launch **StifleR.Installer64.msi**.  


![](https://github.com/RoseSmithTest/Documentation/blob/Images/Quickstart1.PNG)  

![](https://github.com/RoseSmithTest/Documentation/blob/Images/Quickstart2.PNG)  

![](https://github.com/RoseSmithTest/Documentation/blob/Images/Quickstart3.PNG)  

**NOTE: If you select an old expired license file the installer will continue but the StifleR service may stop soon after starting.**  

![](https://github.com/RoseSmithTest/Documentation/blob/Images/Quickstart4.PNG)  

![](https://github.com/RoseSmithTest/Documentation/blob/Images/Quickstart5.PNG)  

![](https://github.com/RoseSmithTest/Documentation/blob/Images/Quickstart6.PNG)  

### Server Installation - Post Installation Checks

* Check that the service is running - not stopped or in any other state  
![](https://github.com/RoseSmithTest/Documentation/blob/Images/Quickstart7.PNG)  
* Navigate to the StifleR installation directory  
![](https://github.com/RoseSmithTest/Documentation/blob/Images/Quickstart8.PNG)  

* Check for the License.nfo files. If this is missing the service may not be licensed properly.
* Open up the configuration file (StifleR.Service.exe.config ) and check that the expected values are present. For a detailed description of each value see the Planning and Deployment Guide  
![](https://github.com/RoseSmithTest/Documentation/blob/Images/Quickstart9.PNG)  

* Open up the Windows Event Viewer MMC and check that StifleR Server events are being logged:  
![](https://github.com/RoseSmithTest/Documentation/blob/Images/Quickstart10.PNG)  

* Open up wbemtest.exe and connect to the Root\StifleR namespace.  
![](https://github.com/RoseSmithTest/Documentation/blob/Images/Quickstart11.PNG)  

* Open up the StifleREngine class:  
![](https://github.com/RoseSmithTest/Documentation/blob/Images/Quickstart12.PNG)  

* Ensure you can see the WMI methods:  
![](https://github.com/RoseSmithTest/Documentation/blob/Images/Quickstart13.PNG) 

* Hit the Instances button:  
![](https://github.com/RoseSmithTest/Documentation/blob/Images/Quickstart14.PNG)  

* You should see the default Instance of the StifleREngine with the ID of 1:  
![](https://github.com/RoseSmithTest/Documentation/blob/Images/Quickstart15.PNG)  

* Select this Instance. Scroll down in the properties window. Ensure that LicensedVersion isnot null and that the other values are similar to those below  
![](https://github.com/RoseSmithTest/Documentation/blob/Images/Quickstart16.PNG)  

## StifleR Client Installation  

### Pre-requisite

* Windows 7 SP1 or later
 * Supported are x86 or x64 versions of the operating systems
 * Professional, Enterprise or Ultimate versions
* Newer Educational SKU is also supported
* Microsoft .Net 4.6.2 must be installed on the client  

The client is a .Net executable with some C++ helper DLLs. It will run on any operating system that is
capable of running .Net 4.6 and BranchCache. This includes most operating systems from Windows
7SP1 and above with the exceptions of Home and other consumer versions of Windows.
Client Modes
• For the purposes of testing we will be installing the StifleR Client in ’Service Mode’
Automated Installation
You can install the StifleR Client interactively, via the MSI wizard based install. This is described in
the StifleR Planning and Deployment guide. For the purposes of expediency and testing however, we
will install the client using the MSI command line.
For example:
To install the StifleR Client with default settings, in Windows Service Based Mode with a single
StifleR server defined , and the URL for the StifleR rules XML download, run the following command
line from an elevated command prompt:
msiexec /i StifleR.ClientApp.Installer64.msi INSTALLTYPE=2 STIFLERSERVERS=http://yourserverfqdn:1414
STIFLERULEZURL="http://yourserverfqdn/StiflerRules/StifleRulez.xml" UPDATERULESTIMERINSEC=”3600” /qn
The full table showing the available MSI properties, switches, options and defaults can be found in
the Planning and Deployment guide.
Post Installation Checks
Service Driven Mode
• Check that the 2Pint Software StifleR Client Service is Running



