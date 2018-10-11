if you need as weblib: on the top of the page add this call 

> _\<? /** LNXMCP-INIT **/ if (function_exists("lnxmcp")==false){ include $\_SERVER["DOCUMENT_ROOT"]."/app.php" ; }; lnxmcp()->imhere(); /** LNXMCP-END **/ ?>
