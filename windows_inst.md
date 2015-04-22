#Windows Installations

A Windows installer package is available for the Doctran base component. Simply download the installer for Windows installations from the releases folder of this repository and double click it to start the installation process. 

The installer will automatically ask you to download and install the required prerequisites if they are not found. You will also be asked to add shortcuts to Doctran's command prompt to the start menu and/or desktop. This is recommended, as loading the command prompt using one of these shortcuts is probably the quickest way of getting started using Doctran.

You may now use Doctran by opening a command prompt and typing 

    Doctran [options] source_files
For details on the available options type   

    Doctran --help

#Compiling from Source
A Mono develop studio solution called "CommandLine" is included within the Commandline folder. This has the Commandline and base projects included. Compiling this solution using Mono Develop or Visual Studio is the easiest way to start using Doctran base's source code.

Doctran is packaged with Saxon's .Net Xslt libraries for convenience. It is quite likely though that within the base project, the references to the Saxon Xslt library will have to be modified to point to your Saxon installation. Saxon-HE can be downloaded from [here](http://sourceforge.net/projects/saxon/files/Saxon-HE/9.6/), or alternatively you can use the library present within your Doctran installation folder. Specifically the following libraries must be referenced:

 * IKVM.OpenJDK.Charsets.dll
 * IKVM.OpenJDK.Core.dll
 * IKVM.OpenJDK.Text.dll
 * IKVM.OpenJDK.Util.dll
 * IKVM.OpenJDK.XML.API.dll
 * IKVM.Runtime.dll
 * saxon9he.dll
 * saxon9he-api.dll