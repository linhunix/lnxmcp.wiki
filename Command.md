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

  - $path | $scopeCtl["path"]

    define the real path where is present the file to be run 

    ex \<app.path\>/\<App\>/\<ModInit\>/\<type\>/\<callname\>\<type\>.php


### Standard
- ->header($header,$flagend);

on scopectl var
  - "header" is $header

on sequencer 
  - "header": with $flagend=false
  - "headerClose" with falgend=true

- ->controller($callname,$ispreload,$scopeIn,$modinit,$subcall,$vendor);
- ->service($callname,$ispreload,$scopeIn,$modinit,$subcall,$vendor);
- ->api($callname,$ispreload,$scopeIn,$modinit,$subcall,$vendor);

[[database]]
- ->query($callname,$ispreload,$scopeIn,$modinit,$subcall,$vendor);
- ->queryR($callname,$ispreload,$scopeIn,$modinit,$subcall,$vendor);

