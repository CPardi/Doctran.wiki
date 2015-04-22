#Prerequisites
Doctran should run on any platform that the Mono 2.8 framework or Microsoft's .Net 4.0 framework can be installed. Doctran, and its plugins, have been tested and found to work on specific platforms available to the developer. These are shown in the list below.</p>

 - Windows XP (64 bit)
 - Windows 7 (32/64 bit)
 - Ubuntu 14.04 (32/64 bit)
 - Fedora 21 (64 bit)

###Windows Systems
Doctran is written entirely in C# and as such on Windows the .Net 4.0 is the only prerequisite for use. This allows Doctran to be used on any Windows operating system back to Windows XP SP3. If you do not have the .Net profile installed or are unsure, then the windows installer will check for and install it if required.

##Unix-based Systems
On non-Windows systems Doctran should run on any platform that the Mono 2.8 .Net framework can be installed. Information on platforms supported and how to install the Mono framework can be found [here](http://www.mono-project.com/download/). The 'mono-complete' package should be installed to avoid “assembly not found” errors occurring. If in doubt you should download and install the open source Doctran base component first and run the tests provided to check compatibility.