##The standard MVC is composed:

Path Route ->  { Model Data Class < -- > Controller } -> View

Where:

- The Model Data Class as normal is the Database Object Class 
- The Controller is the Business logic code 
- The view is a template used to show the data.


## LNXMCP extend and simplify the MVC:

* (ROUTER JSON LOGIC) -> (API CLASS) 
* (ROUTER JSON LOGIC) -> (CONTROLLER CLASS) -> (PAGE TEMPLATE)
* (PAGE TEMPLATE) -> Call sub Blocks -> (CONTROLLER CLASS) -> (BLOCK TEMPLATE)
* (PAGE TEMPLATE) -> Convert Tag to (Blocks Template) <-> (CONTROLLER CLASS) 

### ROUTER JSON LOGIC
The routing is not manged inside the code and not need code to control it.

1) Cfg/PathRewrite.json

This file control if a path or a  sub path (with "*" as filter ) require a header update and/or a redirect.

2)App/mnu/home.<mypath>.json

The lnxmcp class define the first "/" as "home" and all sub "/" are converted in "." 
so for example /dashboard => App/mnu/home.dashboard.json.
all json file contain the standard [[blackbox]] sequence need to generate te page.
On this case not need code but only remember the component need to be called.


###
  
