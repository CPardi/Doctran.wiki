#Color Schemes

## Inbuilt schemes
Doctran supports different color schemes. Included are three schemes:
 * Default
 * CoolBlue
 * Sunshine
 
These can be used by call Doctran with the [--color_scheme](using) option.

## Creating your own
 
You can make you own scheme by adding a LESS stylesheet to the color schemes folder in you Doctran installation directory. Using the [--color_scheme](using) option with a value that is the file name of your LESS stylesheet, will apply the scheme.

You stylesheet can contain the following mixins:
 * .block
 * .active
 * .highlight
 * .background
 * .background2
 * .menuheading
 * .menulink
 * .blocklink

and the following variable:
 * @border

The stylesheet defining the Default scheme is shown below.

    .block() {
    	color: black;
    	background-color: #C8CCDE;
    }
    
    .active() {
    	font-weight: bold;
    	color:black;
    	background-color:#C8CCDE;
    }
    
    .highlight() {
    	color:black;
    	background-color: #B1B5C6;
    }
    
    .background1() {
    	background-color: #E7E7E7;
    }
    
    .background2() {
    	background-color: #EFEFEF;
    }
    
    .menuheading() {
    	color: black;
    }
    
    .menulink() {
    	color: #000BA0;
    }
    
    .blocklink() {
    	color: black;
    	background-color: #EFEFEF;
    }
    	
    @border: grey;