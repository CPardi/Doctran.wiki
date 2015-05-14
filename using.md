#Using Doctran
## Windows
If you have chosen to add shortcut for the Doctran command prompt, then double click it to get started. Once it has loaded you can call Doctran by typing
    
    Doctran [options] source_files

where the options and source_files arguments are described below.

## Unix
If your on a Unix system, then open up a terminal to get started. If you ran the included installer script and added Doctran to your /usr/bin, then you can call Doctran in the same way as shown above.

###Source Files
A source file can be any file with the extension .f90 or with the non-standard, but commonly used, extensions .f95, .f03 or .f08. Please note that although the .f03 and .f08 are accepted by Doctran Fortran 2003 and 2008 constructs are not currently supported. To document source files with different extensions the --extensions flag, described below, can be used.

It is highly recommended that you check the source files compile before trying to generate documentation. Doctran is not a syntax checker, and any errors within your code will be likely to cause Doctran to crash. Any errors within [Doctran comments](doctran_comments.md) should cause a warning or error to be issued. If you find this is not the case please raise an issue.

###Options

Doctran can be supplied with the following options:

* Help

    --plugins              
    This option forces Doctran to check the plugins folder with its installation path for any shared libraries present and write their names and version. Doctran will exit immediately after plugins have been checked.

    --verbose VALUE  
    Sets how much information should written to the screen. VALUE can be the following:
    * 1 - No output apart from fatal errors.
    * 2 - (Default) Basic information output. Statement of the current operation, warning messages and fatal errors are written to the screen.
    * 3 - Detailed information output. Everything from 2 with a lot of information on what is processing.    

    --help, -h           
    Displays usage information.

* I/O

    --save_xml FILE
    Tells Doctran to save the intermediary xml generated during the documentation's generation. FILE is the name and/or path for the xml file.

    --output_dir, -o DIR
    DIR is the output directory for the documentation. If this is not specified then Doctran output the documentation in the current directory. 

    --extensions EXT,       
    EXT should be a comma separated list of any additional extensions your source files may have. (Default: f90,f95,f03,f08)

* Project

    --project_info FILE,    
    FILE is the name and/or path of the project's information file. More details about project files can be found [here](project_files).

* Themes

    --theme, -t NAME,       
    NAME is the name of the theme to be applied. (Default: Default)

    --color_scheme, -c NAME    
    NAME is the name of the color scheme to be used, see [Color Schemes](color_schemes). (Default: Default)


    --overwrite true/false    
    If true then the auxiliary files (css, scripts, etc.) and html files in the output directory will be overwritten. If false then just the html files will be overwritten. (Default: false)