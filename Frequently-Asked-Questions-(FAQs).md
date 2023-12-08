Below are some frequently asked questions regarding JARS

## Installation
### How to install download and install JARS?
1. Download the JARS installer from the releases page in the GitHub repository [here](https://github.com/ravendinata/JARS/releases).
Download the latest release for the best experience since newer release always contain bug fixes and feature improvements.  
2. Run the installer software and follow through.
3. Through the installer steps, you will be asked to install Java if you have not already installed Java previously.
You _**must**_ install Java if you plan to use the autocorrect feature when generating the report documents. If you are not sure, you can install Java at a later time when you are planning to use the autocorrect feature.
4. It is recommended to not directly run the JARS software from the installer once installation is done. Instead, close the installer, then search for the program in the Windows start menu. This is because the installer needs to inject variables into the OS environment and it takes some time to get the environment updated.

### What OS can JARS be installed on?
As of the time writing of this wiki, JARS can unfortunately only run on Windows 10 or Windows 11. There are no plans yet to build JARS for Mac OS anytime soon because demand is low.

### Why is the JARS installer file very huge?
The JARS installer packages an offline installer of Java Runtime Edition (JRE) as well as the entire Language Tool package which are both used for the autocorrect feature in the software. There are plans to have a separate installer that does not include these packages and hence have a smaller file size. With the minimal installer, installation of Java Runtime Edition (or simply Java) as well as Language Tool package is optional and can be done only when autocomplete is to be used.

## Bug and Issue Reporting
### How can I report an issue I am having?
There are two methods of reporting this. If you are able to provide full details of the bug and the potential cause (for example you can supply the error shown in the console), you can [open a new issue](https://github.com/ravendinata/JARS/issues) on this GitHub repository. Please take care to include all relevant details, include the entire trace of the error, how to reproduce the bug/issue, and the files that you use when the error happens.

If you are not familiar at all with the issue, don't know what caused the issue, go to the [discussions page](https://github.com/ravendinata/JARS/discussions/categories/bug-report) or check the [Q&A section](https://github.com/ravendinata/JARS/discussions/categories/q-a) of this repository. Make sure to tell your story in detail when you are submitting a new discussion.