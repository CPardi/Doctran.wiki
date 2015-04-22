#Unix-like Installations

To install Doctran on Unix systems, such as Ubuntu or Mac, please make sure that your have installed the "mono-complete" package for your system. Details on how to do this can be found on Mono's [homepage](http://www.mono-project.com/download/).

Once this is complete you are ready to install Doctran. This is can be done using the following steps:

 - Firstly, download the .tar.gz file for Unix-like installations from the releases folder of this repository. 
 - Untar the Doctran folder in the directory you wish to have Doctran installed. 
 - Open a terminal within the Doctran folder and run "sh ./INSTALL.sh".
 - You will be asked if you want to add a symbolic link from Doctran to your /usr/bin/ folder. This will allow you to call Doctran from any folder. Confirming will require root access and you will be prompted to enter your root password.

You may now use Doctran by opening a terminal and typing 

    Doctran [options] source_files
For details on the available options type   

    Doctran --help

#Compiling from Source
An Mono develop studio solution called "CommandLine" is included within the Commandline folder. This has the Commandline and base projects included. Compiling this solution using Mono Develop is the easiest way to start using Doctran base's source code.

The Doctran base project contains references to Saxon's Xslt library. Saxon-HE can be downloaded from [here](http://sourceforge.net/projects/saxon/files/Saxon-HE/9.6/). However. only a Windows installer is provided for .Net installations. Therefore, it is probably easiest to reference the libraries provided within your Doctran installation folder. Specifically the following must be referenced:

 * IKVM.OpenJDK.Charsets.dll
 * IKVM.OpenJDK.Core.dll
 * IKVM.OpenJDK.Text.dll
 * IKVM.OpenJDK.Util.dll
 * IKVM.OpenJDK.XML.API.dll
 * IKVM.Runtime.dll
 * saxon9he.dll
 * saxon9he-api.dll