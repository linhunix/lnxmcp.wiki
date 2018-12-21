**your_file.php**

`<? /*LNXMCP-INIT*/ if (function_exists("lnxmcp")==false){ include $_SERVER["DOCUMENT_ROOT"]."/app.php" ; }; lnxmcp()->imhere(); /*LNXMCP-END*/ ?>`

your code ...... or your html content 

`<? lnxmcp()->showblock("callback"); ?>`

**Folder: App\tpl\callback\Block\callbackBlock.inc.php**
''<div>hello word by my block</div>'' 