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

2) App/mnu/home.<mypath>.json

The lnxmcp class define the first "/" as "home" and all sub "/" are converted in "." 
so for example /dashboard => App/mnu/home.dashboard.json.
all json file contain the standard [[blackbox]] sequence need to generate te page.
On this case not need code but only remember the component need to be called.


### CONTRLLER CLASS // API CLASS

#### The Controller Class
 is very easy class base on mcpControllerModelClass as extend of  mcpBaseModelClass.

The extend class has a pre-defined custom protected methods:
- moduleCore() is the standard business logic 
- moduleSingleTon, this was run only at first execution 

the Controller class if present call the service of this specific module to integrate the Model commmand.

#### The Api class 
is an evolution of the Controller based on mcpPageApiModelClass
The pre-defined portected method for the custom business logic 
- moduleSingleTon, this was run only at first execution 
- ApiStart() used at init of execution 
- ApiEnd() used at end of the execution 

on the middle of the execution it's integrate the new array element "event" and on based of them 
call different method 

so for example event "update"

- If the first run execute moduleSingleTon()
- ApiStart()
- update()
- ApiEnd()

The Structure on this case is : 

                    (Other Mcp Component)
    ScopeIn/Ctl array ->   <\//\> (controller/api class) ->return value
                      (Service Class)

  
