
### Primary Vars 
-  see [[$scopeCtl]] (include all commands vars )
-  see [[$scopeIn]]
-  see [[$scopeOut]]


### Standard (var $type or \<command\>)
- ->[[header]] ($header,$flagend);

- ->[[controller]] ($callname,$ispreload,$scopeIn,$modinit,$subcall,$vendor);
- ->[[service]] ($callname,$ispreload,$scopeIn,$modinit,$subcall,$vendor);
- ->[[api]] ($callname,$ispreload,$scopeIn,$modinit,$subcall,$vendor);

[[database]]
- ->query($callname,$ispreload,$scopeIn,$modinit,$subcall,$vendor);
- ->queryR($callname,$ispreload,$scopeIn,$modinit,$subcall,$vendor);
- ->queryCommonR($callname,$ispreload,$scopeIn,$modinit,$subcall);
- ->queryJsonR($callname,$scopeIn,$modinit);
- ->queryArrayR($scopeIn);


#### Template 
- ->[[page]] ($page, $scopeIn, $modinit,$vendor)
- ->[[block]] ($block, $scopeIn, $modinit,$vendor)

[[mail]]
- ->mail($page, $scopeIn, $modinit)

#### Complex
 - ->[[showPage]] ($block, $scopeIn, $modinit, $pageinit)
 - ->[[showBlock]] ($block, $scopeIn, $modinit, $pageinit)
