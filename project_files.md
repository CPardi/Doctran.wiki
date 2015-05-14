#Project Files

The project file contains information about the current project. Currently the following options are supported:

* Name (Max 1): The projects name to be display within the header and title.    
* Description (Max 1)
    * Basic: This is used as the projects subtitle within the header.
    * Detailed: This is used as the description section within the project's index page.

* Author (No Max): Authors are display within a section on the project's index page. It has two components.
    * Name (Max 1): The author's name.
    * Email (Max 1): The author's email will be displayed as a mailto link.
    * Affiliation (Max 1): The author's institution or work place.

* Markup (Max 1): The type of markup used for detailed descriptions. TYPE must take the value text, html or markdown. (Default: markdown)

* ShowSource (Max 1)
    * Type (No Max): The type of code block that syntax highlighted source code should be included on its page. This option mat be specified multiple times and take any value of File, Module, Type, Assignment, Overload, Operator, Function or Subroutine. By default the source will be shown for functions and subroutines.

* Searchable (Max 1)
    * Type (No Max): The type of code block that should be indexed and viewable within the documentation search results. This option mat be specified multiple times and take any value of File, Module, Type, Assignment, Overload, Operator, Function or Subroutine. By default every block is made searchable.

An example project file is given below.

    Name: My Project
    A brief description
    > A detailed description. 

    Author:
    > Name: Chris
    > Email: support@doctran.co.uk
    > Affiliation: Doctran

    Markup: Markdown    

    ShowSource:
    > Type: Type
    > Type: Assignment
    > Type: Overload
    > Type: Operator
    > Type: Function
    > Type: Subroutine    

    Searchable:
    > Type: File
    > Type: Module
    > Type: Type
    > Type: Assignment
    > Type: Overload
    > Type: Operator
    > Type: Function
    > Type: Subroutine    

One will notice that the above is the same form as a information element, except without the preceding "!>". This is for consistency and code reuse.