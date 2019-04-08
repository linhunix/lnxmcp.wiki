lnxmcp v3 introduce the array blackbox logic 

* standard concept 

    [data in] -> blackbox -> [data out]

* lnxmcp blackbox 

    [arrays in  ($scopeCtl and $scopeIn)] -> blackbox -> [array out ("return" as data and (status , ipl and msg) as control)]

  * arrays in are:
    * $scopeCtl (Control parameters )
    * $scopeIn (Data input)
  * arrays out are:
    * [return] data output
    * [status] status execution 
    * [ipl] execution state messages 
    * [msg] execution message 



 