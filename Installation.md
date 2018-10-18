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

The client is a .Net executable with some C++ helper DLLs. It will run on any operating system that is capable of running .Net 4.6 and BranchCache. This includes most operating systems from Windows 7SP1 and above with the exceptions of Home and other consumer versions of Windows.  

### Client Modes
* For the purposes of testing we will be installing the StifleR Client in ’Service Mode’ 

### Automated Installation  

You can install the StifleR Client interactively, via the MSI wizard based install. This is described in the StifleR Planning and Deployment guide. For the purposes of expediency and testing however, we will install the client using the MSI command line.  

For example:  

To install the StifleR Client with default settings, in Windows Service Based Mode with a single StifleR server defined, and the URL for the StifleR rules XML download, run the following commandline from an elevated command prompt: 

`msiexec /i StifleR.ClientApp.Installer64.msi INSTALLTYPE=2 STIFLERSERVERS=http://yourserverfqdn:1414
STIFLERULEZURL="http://yourserverfqdn/StiflerRules/StifleRulez.xml" UPDATERULESTIMERINSEC=”3600” /qn ` 


The full table showing the available MSI properties, switches, options and defaults can be found in the Planning and Deployment guide.  

### Post Installation Checks
#### Service Driven Mode
* Check that the 2Pint Software StifleR Client Service is Running  
![](https://github.com/RoseSmithTest/Documentation/blob/Images/Quickstart17.PNG)  

* Check that the service is generating Event log entries to the StifleR event log  

## StifleR Network Locations
Once you install the StifleR client on some test systems, they will report to the StifleR server, which will start to populate the Location information based on the data sent back from the clients.  

Each ’newly discovered’ location/subnet has a set of default parameters, and for the purposes of testing, there are some configuration changes that should be made to enable optimal performance while testing.  

### Configure Subnet Bandwidth 

On the StifleR server – run the following command from an elevated Command prompt  

`wmic /namespace:\\root\stifler path Subnets.SubnetId="xxx.xxx.xxx.xxx" set TargetBandwidth=xxxx`  

Where xxx.xxx.xxx.xxx is the subnet ID of your test location and Xxxx is the target bandwidth that you wish to allow for that subnet in Kilobits. So 1024 = 1 Mbit  

The Target Bandwidth is the network bandwidth usage limit that is defined for ALL StifleR clients at that location – so if the limit is set to 4Mbit/S – then the TOTAL bandwidth usage across all clients at that location wil not exceed that limit.  

### Populate Subnet Summary Information
The summary information for a subnet provides an easy to read description of the subnet in the StifleR dashboards.   
Run the following commands from an elevated Command prompt.  

`wmic /namespace:\\root\stifler path Subnets.SubnetId="192.168.138.0" set Description=”TestLocation”`
`wmic /namespace:\\root\stifler path Subnets.SubnetId="192.168.138.0" set Town=”SomeTown”`
`wmic /namespace:\\root\stifler path Subnets.SubnetId="192.168.138.0" set Country=”USA”`  

You can of course substitute the entries above with those of you own choosing.

### Configure Delivery Optimization
If you are using Windows 10 Delivery Optimization, StifleR can ensure that the correct Peer to Peer boundaries are respected. In order to configure this capability, run the following command from an elevated command prompt on the Stifler Server. 

`wmic /namespace:\\root\stifler path Subnets.SubnetId=" xxx.xxx.xxx.xxx " set DODownloadMode=”2”`  

`wmic /namespace:\\root\stifler path Subnets.SubnetId=" xxx.xxx.xxx.xxx " set DOGroupID=”99999999-`
`9999-9999-999999999999”  `  

The DOGroupID must be a unique GUID. You can generate a GUID using PowerShell (New-GUID command) or you could copy the guid of the subnet itself and use that.  

Once the above parameters are set, the Delivery Optimization clients will only share content with other clients that have the same Group ID.
The quickstart configuration is now complete and you are ready to start testing the functionality of StifleR.  

Open the main dashboard on the StifleR server – [http://myserver/stiflerdashboard/#/all](http://myserver/stiflerdashboard/#/all)  

There you should now see the clients that were added in the previous steps. Drill down to your test subnet using the pop-out menu on the left side of the main dashboard to see more detailed info.

# Example StifleR Rules Definition
The following XML can be pasted into a text file and should be named StifleRulez.xml and placed on a server that is accessible to you clients via a virtual folder in IIS.  

`<StifleRData xmlns="http://schemas.microsoft.com/win/2004/08/events/event">`  
 `<VersionInfo>`  
 `<Issuer>2Pint Software</Issuer>`  
 `<Version>1.5</Version>`  
 `<Date>04/10/2017</Date>`  
 `</VersionInfo>`  
 `<TypeData>`  
 `<Type TypeID="1" Match="Contains">Push Notification Platform Job</Type>`  
 `<Type TypeID="2" Match="Equals">WU Client Download</Type>`  
 `<Type TypeID="100" Match="Equals">Windows Store</Type>`  
 `<Type TypeID="101" Match="Equals">OM Updates Client Download</Type>`  
 `<Type TypeID="102" Match="Equals">UpdateBinary</Type>`  
 `<Type TypeID="103" Match="URLContains" Internet="1">syntaro.com</Type>`  
 `<Type TypeID="3" Match="Equals">SkypeUpdate</Type>`  
 `<Type TypeID="4" Match="Equals">Setup Installer</Type>`  
 `<Type TypeID="5" Match="Equals">Font Download</Type>`  
 `<Type TypeID="6" Match="Contains">DMRCBitsJob</Type>`  
 `<Type TypeID="7" Match="Contains">Microsoft Outlook Offline Address Book</Type>`  
 `<Type TypeID="9" Match="Equals">Silverlight Updater</Type>`  
 `<Type TypeID="10" Match="Contains">.crx</Type>`  
 `<Type TypeID="10" Match="Contains">chrome</Type>`  
 `<Type TypeID="11" Match="URLContains" Internet="1">adobe.com</Type>`  
 `<Type TypeID="12" Match="Contains">AdbeRdr</Type>`  
 `<Type TypeID="13" Match="Contains">CCMSETUP DOWNLOAD</Type> <!--ConfigMgr Auto upgrade client job-->`  
 `<Type TypeID="14" Match="URLContains">SCCM_BranchCache$</Type> <!--All types of PeerCache transfers-->`  
 `<Type TypeID="21" Match="URLContains">SMS_MP</Type> <!-- All ConfigMgr MP Traffic-->`  
 `<Type TypeID="26" Match="Equals" UserInitiated="1" CCMDTSType="4" WinPE="1">CCMDTS Job</Type> <!--WinPE Initiated by user, typically OS deployments started by techies-->`  

 `<Type TypeID="25" Match="Equals" UserInitiated="0" CCMDTSType="4" WinPE="1">CCMDTS Job</Type> <!--WinPE Initiated Not started by user, typically OS deployments with required deployment-->`  

 `<Type TypeID="22" Match="Equals" UserInitiated="1" DownloadOnDemand="1" CCMDTSType="4">CCMDTS Job</Type> <!--User in full OS Initiated TS set to Download on Demand, typically OS deployments started by user from SW center-->`   

 `<Type TypeID="22" Match="Equals" UserInitiated="0" DownloadOnDemand="1" CCMDTSType="4">CCMDTS Job</Type> <!--TS pushed in full OS set to Download on Demand, typically pushed from Server as required deployment-->`  

 `<Type TypeID="22" Match="Equals" UserInitiated="1" CCMDTSType="8">CCMDTS Job</Type> <!--User in full OS Initiated Application/Virtual deployment started by user from SW center-->`  

 `<Type TypeID="26" Match="Equals" UserInitiated="1" CCMDTSType="4">CCMDTS Job</Type> <!--User in full OS Initiated TS with download all content before starting TS-->`  

 `<Type TypeID="26" Match="Equals" UserInitiated="0" CCMDTSType="4">CCMDTS Job</Type> <!--Required TS in full OS Initiated by a mandatory/required deployment-->` 
 
 `<Type TypeID="27" Match="Equals" UserInitiated="1" CCMDTSType="0">CCMDTS Job</Type> <!--User initiated Pkg/Programs started from SW center-->`  

 `<Type TypeID="23" Match="Equals" CCMDTSType="5">CCMDTS Job</Type> <!--All types of updates from ConfigMgr-->`  
 `<Type TypeID="24" Match="Equals">CCMDTS Job</Type> <!--All other types of ConfigMgr downloads-->`  

 `<Type TypeID="70" Match="SmallerThan" Internet="0">32768</Type>`  
 `<Type TypeID="71" Match="LargerThan" Internet="0">1073741824</Type>`  
 `<Type TypeID="72" Match="SmallerThan" Internet="1">32768</Type>`  
 `<Type TypeID="73" Match="LargerThan" Internet="1">1073741824</Type>`  
 `<Type TypeID="80" BranchCache="1" Internet="1" />`  
 `<Type TypeID="81" BranchCache="1" Internet="0" />`  
 `<Type TypeID="82" BranchCache="0" Internet="1" />`  
 `<Type TypeID="83" BranchCache="0" Internet="0" />`  
 `<!--<Type TypeID="0" Match="Unknown">Unknown</Type>-->`  
 `<!--`  
 `//Prioriry Cheat Sheet`  
 `ForeGround = 0,`  
 `High = 1,`  
 `Normal = 2,`  
 `Low = 3,  `  



 `//Rulez matching cheat sheet`  
 `"Match" == "Contains", C# operation:: DisplayName.Contains()`  
 `"Match" == "StartsWith", C# operation:: DisplayName.StartsWith()`  
 `"Match" == "Equals", C# operation:: node.Value == job.DisplayName`  
 `"Match" == "URLContains", C# operation:: url.Contains()`  
 `"Match" == "SmallerThan", C# operation:: node.Value < job.Progress.BytesTotal`  
 `"Match" == "LargerThan", C# operation: node.Value > job.Progress.BytesTotal`  
`-->`  


 `</TypeData>`  
 `<DownloadTypes>`  
 `<Download TypeID="0" Priority="3" Name="Unknown Job"/>`  
 `<Download TypeID="1" Priority="1" Name="Windows Platform"/>`  
 `<Download TypeID="2" Priority="1" Name="Windows Update"/>`  

 `<Download TypeID="3" Priority="3" Name="Skype"/>`  
 `<Download TypeID="4" Priority="3" Name="Windows Setup Installer"/>`  
 `<Download TypeID="5" Priority="3" Name="Office Font Download" />`  
 `<Download TypeID="6" Priority="3" Name="Windows Device Management"/>`  
 `<Download TypeID="7" Priority="3" Name="Microsoft Outlook OAB" />`  
 `<Download TypeID="9" Priority="3" Name="Silverlight Updater"/>`  
 `<Download TypeID="10" Priority="3" Name="Google Chrome" />`  
 `<Download TypeID="11" Priority="3" Name="Adobe"/>`  
 `<Download TypeID="12" Priority="3" Name="Adobe" Bandwidth="256"/>`  
 `<Download TypeID="14" Priority="0" Name="ConfigMgr PeerCache" />`  

 `<Download TypeID="20" Priority="2" Name="ConfigMgr Client Upgrade"/>`  
 `<Download TypeID="21" Priority="0" Name="SCCM Policy" />`  
 `<Download TypeID="22" Priority="1" StifleRPriority="1" Name="ConfigMgr User App" Bandwidth="512" />`  
 `<Download TypeID="25" Priority="1" StifleRPriority="1" Name="ConfigMgr TS" Bandwidth="512" />`  
 `<Download TypeID="26" Priority="1" StifleRPriority="1" Name="ConfigMgr User TS" Bandwidth="512" />`  
 `<Download TypeID="27" Priority="1" StifleRPriority="1" Name="ConfigMgr User Pkg/Prg" Bandwidth="512" />`  
 `<Download TypeID="23" Priority="2" StifleRPriority="2" Name="ConfigMgr Software Updates" />`  
 `<Download TypeID="24" Priority="3" StifleRPriority="3" Name="ConfigMgr Generic" />`  
 `<Download TypeID="25" Priority="0" Name="ConfigMgr PeerCache" />`  
 `<Download TypeID="70" Priority="2" Name="Small Internal Prio 2" Bandwidth="64" />`  
 `<Download TypeID="71" Priority="3" Name="Large Internal Prio 3" Bandwidth="2" />`  
 `<Download TypeID="72" Priority="2" Name="Small Internet Prio 2" Bandwidth="128" />`  
 `<Download TypeID="73" Priority="3" Name="Large Internet Prio 3" Bandwidth="256" />`  

 `<Download TypeID="80" Priority="2" Name="BranchCache External" Bandwidth="64" />`  
 `<Download TypeID="81" Priority="2" Name="BranchCache Internal" Bandwidth="2" />`  
 `<Download TypeID="82" Priority="3" Name="Non BranchCache External" Bandwidth="128" />`  
 `<Download TypeID="83" Priority="3" Name="Non BranchCache Internal" Bandwidth="256" />`  
 `<Download TypeID="100" Priority="2" Name="Windows Store"/>`  
 `<Download TypeID="101" Priority="2" Name="Microsoft Intune"/>`  
 `<Download TypeID="102" Priority="3" Name="MS OneDrive Updater"/>`  
 `<Download TypeID="103" Priority="2" Name="Syntaro Content"/>`  
 `</DownloadTypes>`  
`</StifleRData>`  


