## usage 
 -  $scopeOut=lnxmcp()->module ($callname,$path,$ispreload,$scopeIn,$modinit,$subcall,$vendor,$type)
    Esecute a module with return 
 -  lnxmcp()->template ($callname,$path,$ispreload,$scopeIn,$modinit,$subcall,$vendor,$type)
    Esecute a template with out return (render)
 -  $scopeOut=lnxmcp()->runCommand($scopeCtl,$scopeIn);
 -  $scopeOut=lnxmcp()->\<command\>($args);

### Primary Vars 
  - $scopeCtl is scope control : 

    an array with all command settings configuration need to define a request

  - $callname | $scopeCtl["name"]

    define the value used to register this specific value on global config 

    ex app.\<command\>.\<$callname\>

  - $modinit|$scopeCtl["modinit"]

    define the module to be used to init the callername

  - $vendor|$scopeCtl["vendor"]

    define the vendor to be used to init the callername

  - $path | $scopeCtl["path"]

    define the real path where is present the file to be run 

    ex \<app.path\>/\<vendor\>/\<ModInit\>/\<type\>/\<callname\>\<type\>.php

    ex namespace \\\\\<vendor\>\\\<ModInit\>\\\<type\>\\\<callname\>\<type\>

  - $ispreload|$scopeCtl["ispreload"]

    boolean value - define if only load a configuration (true) or need esecute the run method (false)

  - $subcall | $scopeCtl["subcall"]

    used to define a special method use to esecute or init a specific module

  - $type | $scopeCtl["type"]
    
    typology of module used on this spcific call 

    ex Controller / Api / Block / Page / Service .....

  - $ScopeIn | $scopeCtl[input] or normal input val

    Input value array need to execute the program 

  - $scopeOut 

    Output value array as result of the execution of this specific module 

### Standard (var $type or \<command\>)
- ->header($header,$flagend);

on $scopectl var
  - "header" is $header

on sequencer 
  - "header": with $flagend=false
  - "headerClose" with falgend=true

- ->controller($callname,$ispreload,$scopeIn,$modinit,$subcall,$vendor);

    run a specific controlle and return $scopeout vars 
- ->service($callname,$ispreload,$scopeIn,$modinit,$subcall,$vendor);
- ->api($callname,$ispreload,$scopeIn,$modinit,$subcall,$vendor);

[[database]]
- ->query($callname,$ispreload,$scopeIn,$modinit,$subcall,$vendor);
- ->queryR($callname,$ispreload,$scopeIn,$modinit,$subcall,$vendor);

