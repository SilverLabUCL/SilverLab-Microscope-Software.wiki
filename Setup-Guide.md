**# Setup**

**## Hardware requirements**
**Minimum requirements for full software functionality**
•	OS: Windows 10
•	RAM: 8GB
•	Monitor resolution: 1920 x 1080
•	Data drive throughput: 750MB/s supported by the motherboard’s front serial bus.
•	Data drive size: 1TB recommended

**Minimum requirements for demo mode only**
•	OS: Windows 10
•	RAM: 2GB
•	Monitor resolution: 1920 x 1080

**## Install LabVIEW**

**### Labview core**

**We currently recommend LabView 2020.** The initial release of the source code was in LabVIEW 2013 and LabVIEW 2017 and has been recently upgraded to LabVIEW 2020.
_If you use a higher version of LabVIEW and save the code, it will no longer be possible to open that source code in a previous version of LabVIEW. To enable collaboration, ensure that you are using the same LabVIEW version as that used by the Silver Lab._

**### Required Modules, Toolkits, Drivers, & Dependencies**

**NI Drivers:**
•	CompactRIO
•	NI FlexRIO Modular IO.
•	NI R Series Multifunction RIO
•	NI System
•	NI Serial
•	NI DAQmx
•	NI IMAQ
•	NI RIO
•	NI VISA

**NI Modules: **
_to install these later on, you can use the NI Packet Manager_

•	Vision Development module
•	LabView FPGA module
•	Labview Real Time module?

**NI Toolkits**
_These may be proposed as additional modules during the installation, or can be installed afterwards from the VIPM_
•	Report Generation toolkit
•	NI Biomedical Toolkit

**Other NI Vi's**
Installing required VI packages manager (JKI VIPM). VIPM installs by default with the most recent LabVIEW versions. If unavailable, download from http://vipm.jki.net/
Once installed; install
* all the OpenG packages
* all the MGI packages
* power GTools. power GTools needs an additional license.
* NI Biomedical toolkit (this one must be installed by running VIPM qs an admin) 

![image](https://github.com/SilverLabUCL/SilverLab-Microscope-Software/assets/4489460/93b2df6d-5105-47d9-97f6-5c618c9bd17a)


**### Other Source Code Dependencies**
•	Matlab 2021a
* > list of dependencies to add
•	NPCap, using the winpcap compatibility option

**## LabView software source code**
 
* Download source code from GitHub link here : https://github.com/SilverLabUCL/SilverLab-Microscope-Software
* Download the zip and extract in the appropriate folders
* Installing the common Vis directory in LabVIEW’s User.llb 
Before you attempt to open the top level VI first time, copy the ‘My Palettes.lib’ folder (found in ‘…\Add on\Common VIs\My Palettes’) to C:\Program Files (x86)\National Instruments\LabVIEW 2017\user.lib\My Palettes.lib (or similar folder depending on LabVIEW version). The ‘My Palettes.lib’ is one of the folders you downloaded.
_Zipped backups have been included but do not use those backups. You must install the above packages properly via VIPM. _

## Setup folder

To update. indicate where to move files

## Guide through first start

## Troubleshooting

If when you try to open the top level VI, LabVIEW complains that certain Vis are missing this is because one or more required VI packages are missing. You can locate the missing packages and install them easily through VIPM. (Hint: The name prefix of missing VIs will typically match the name of the package the missing VIs belong to). Below you can see a screenshot of the VIPM window listing all available packages. The LabVIEW icon appears next to those packages that have been installed.


 