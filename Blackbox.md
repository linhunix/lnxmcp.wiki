lnxmcp v3 introduce the array blackbox logic 

* standard concept 

    [data in] -> blackbox -> [data out]

* lnxmcp blackbox 

    [arrays in ] -> blackbox -> [array out ]

  * arrays in are:
    * $scopeCtl (Control parameters )
    * $scopeIn (Data input)
  * arrays out are:
    * [return] data output
    * [status] status execution 
    * [ipl] execution state messages 
    * [msg] execution message 

## Why
because an array is easy do define is compatible with json, shell argv, and rest api
and can be manipulate from non php developer (ex customer ) 

 

 