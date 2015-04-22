#Unix-based Installations

## Installing
Information about installing Doctran can be found [here](http://www.doctran.co.uk/pages/download).

## Compiling the Source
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