lnxmcp v3 introduce the array blackbox logic 

A blackbox is an code where the develop or the designer don't need to know the content but only the request information (As data in ) and the results (as data out ) 

* standard concept 

    [data in] -> blackbox -> [data out]

    [request] -> [ code ] -> [results ]


* lnxmcp blackbox 

    [arrays in ] -> blackbox -> [array out ]

  * arrays in are:
    * [[$scopeCtl]] (Control parameters )
    * [[$scopeIn]] (Data input)
  * arrays out are:( [[$scopeOut]] )
    * [return] data output
    * [status] status execution 
    * [ipl] execution state messages 
    * [msg] execution message 

## The lnxmcp blackbox comand are :
   * [[lnxMcpTag]]  ()
   * [[lnxMcpCmd]]  ()
   * [[lnxHtmlPage]]  ()
   * lnxmcp()->[[runTag]]  ()
   * lnxmcp()->[[runCommand]] ()
   * lnxmcp()->[[runSequence]] ()
   * lnxmcp()->[[runMenu]]  ()
   * lnxmcp()->[[converTag]]  ()

## Why
because an array is easy do define is compatible with json, shell argv, and rest api
and can be manipulate from non php developer (ex customer ) 

And more, the black box logic, permitting to a developer or the designer to use the functionality since the first second, and so reduce the productive time. 


 

 