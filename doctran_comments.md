#Doctran Comments

Fortran comments that begin with "!>" are treated as Doctran comments. Only whitespace is allowed before a Doctran comment, otherwise it will be ignored. Normal Fortran comments, i.e. beginning with "!" but not "!>", are also ignored.

Currently, three types of Doctran comment are available, which I have dubbed descriptions, named descriptions and information elements.

Doctran comments can include text, xhtml segments to allow lists, tables, etc to be included within your documentation.

If the documentation user has JavaScript enabled and an internet connection then you may include latex markup using [Mathjax notation](http://docs.mathjax.org/en/latest/start.html#putting-mathematics-in-a-web-page). 

##Descriptions
A description can be placed anywhere within a block to describe that blocks purpose. In the case of declarations of variables-like objects, a description must be placed on the line directly beneath the declaration line. A variable-like object refers to variables, arguments and components.

A description contains two components, a basic and a detailed component. Any line beginning with "!>" is read by Doctran as a basic component of a description. The basic description is used on the block it describe's documentation page, and in references to that block elsewhere in the documentation.

The detailed part of a description is only seen within the blocks documentation page within its own section. Doctran will treat any line beginning with "!>>" as a detailed description component. Note, a variable-like object can only contain a basic description component. Detailed descriptions can contain markdown if enabled (See [project files](project_files)). Note that section headings are given by `<h3>` tags in html or the `###` in markdown. Doctran will automatically make the content between headings foldable.

If required, a description maybe split onto multiple lines by starting the next line with "!>" or "!>>" for basic and detailed components respectively.

An example of some valid descriptions are shown below.

```fortran
    type Vector_1d
        !> A basic description.
        !> Another line may be included and must be directly below the previous line.
        !>> A detailed description.
        !>> The same applies for a multi-line detailed descriptions.
        
        real x_1
        !> A basic description of a variable. This must be directly below the declaration.
    end type
```

## Named Descriptions
A named description allows more flexibility when specifying your descriptions. There main purpose is to allow the description of variable-like objects, when several of them are declared on a single line. Any line with the form "!> NAME - DESCRIPTION", where NAME is a string of alpha numeric characters, will be interpreted by Doctran as a named description. As with all Fortran names the NAME specified is not case sensitive.

An example of some valid named descriptions are shown below.

```fortran
    type Vector_2d
        real x_1, x_2
        !> x_1 - A real variable holding the value of the vector in the x direction.
        !> x_2 - A real variable holding the value of the vector in the y direction.
    end type
```

Doctran will search within a block and also its parent block for names matching the description's name. This allows for a different style of commenting to be used as shown below.

```fortran
    !> Vector_2d - A type containing two real components, representing the two degrees of freedom.
    !>> Mathematically this type represents the following:
    !>> \[ \vec{x} = \left(\begin{array}{c} x_1 \\ x_2 \end{array} \right) \]
    type Vector_2d
        !> x_1 - A real variable holding the value of the vector in the x direction.
        !> x_2 - A real variable holding the value of the vector in the y direction.
        real x_1, x_2
    end type
```

## Information Elements
An information element specifies a specific property of a block. Any line of the form "!> TYPE : DESCRIPTION", where TYPE is a string of alpha numeric characters, will be interpreted by Doctran as a information element. The TYPE specification is not case sensitive.

Any line of the form "!>> COMPONENT : DESCRIPTION" will be interpreted as a sub-component of the TYPE above. Again the COMPONENT is not case sensitive. See the author example below.

Currently only an author information element is supported by Doctran. However, if you would like additional information element types to be included, raise a Github issue and I'll see what I can do.

Below the values TYPE can take are shown.

####Author
An author information element is used to specify the name, email and affiliation of the author who wrote that block of code. It may be placed within any block of code and the information will be shown on that block's documentation page. The unique author names within all blocks are collect and also shown on the project's index page.

Below shows an example of an author information element.
```fortran
    subroutine equals(lhs, rhs)
    !> Author:
    !>> Name: Bob
    !>> Email: bob@example.com
    !>> Affiliation: A Different Fortran Software Company
        
        type(Vector_1d),intent(inout) :: lhs
        type(Vector_1d),intent(in) :: rhs
                
        lhs%x_1 = rhs%x_2
        
    end subroutine
```