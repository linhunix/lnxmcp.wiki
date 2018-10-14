## usage 
 -  $scopeOut=lnxmcp()->module (**$callname**,$path,$ispreload,$scopeIn,$modinit,$subcall,$vendor,$type)
    Esecute a module with return 
 -  lnxmcp()->template (**$callname**,$path,$ispreload,$scopeIn,$modinit,$subcall,$vendor,$type)
    Esecute a template with out return (render)
 -  [[$scopeOut]]=lnxmcp()->runCommand([[$scopeCtl]],[[$scopeIn]]);
 -  [[$scopeOut]]=lnxmcp()->**\<command\>**($args);

### Primary Vars 
  see [[$scopeCtl]]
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

