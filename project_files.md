#Project Files

The project file contains information about the current project. Currently the following options are supported:

* Name (Max 1): The projects name to be display within the header and title.    
* Description (Max 1)
    * Basic: This is used as the projects subtitle within the header.
    * Detailed: This is used as the description section within the project's index page.

* Author (No Max): Authors are display within a section on the project's index page. It has two components.
    * Name: The author's name.
    * Email: The author's email will be displayed as a mailto link.
    * Affiliation: The author's institution or work place.

An example project file is given below.

    Name: My Project
    Description:
    > Basic: Chris's Project
    > Detailed: This project contains types and procedures.
    Author:
    > Name: Chris
    > Email: support@doctran.co.uk
    > Affiliation: Doctran
    
One will notice that the above is the same form as a information element, except without the preceding "!>". This is for consistency and code reuse.