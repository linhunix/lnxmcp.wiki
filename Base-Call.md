if you need as weblib: on the top of the page add this call 

> \<? /** LNXMCP-INIT \*\*/ if (function_exists("lnxmcp")==false){ include $\_SERVER["DOCUMENT_ROOT"]."/app.php" ; }; lnxmcp()->imhere(); /** LNXMCP-END \*\*/ ?>

## usage see [[Commands]]
 -  $scopeOut=lnxmcp()->module (**$callname**,$path,$ispreload,$scopeIn,$modinit,$subcall,$vendor,$type)
    Esecute a module with return 
 -  lnxmcp()->template (**$callname**,$path,$ispreload,$scopeIn,$modinit,$subcall,$vendor,$type)
    Esecute a template with out return (render)
 -  [[$scopeOut]]=lnxmcp()->runCommand([[$scopeCtl]],[[$scopeIn]]);
 -  [[$scopeOut]]=lnxmcp()->**\<command\>**($args);
