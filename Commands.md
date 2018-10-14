
### Primary Vars 
-  see [[$scopeCtl]]
-  see [[$scopeIn]]
-  see [[$scopeOut]]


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

