**your_file.php**

`<? /*LNXMCP-INIT*/ if (function_exists("lnxmcp")==false){ include $_SERVER["DOCUMENT_ROOT"]."/app.php" ; }; lnxmcp()->imhere(); /*LNXMCP-END*/ ?>`

your code ...... or your html content 

`<? lnxmcp()->showblock("callback"); ?>`

**Folder: App\tpl\callback\Block\callbackBlock.inc.php**

`<div>hello word by my block</div>`

**App\mod\callback\Controller\callbackController.php**

> `<?php`
>
> `//namespace [MiaApp|LinHUniX]\callback\Controller; on php 5.4 on more`
>
> `use LinHUniX\Mcp\Model\mcpBaseModelClass;`
>
> `//class callbackController extends mcpBaseModelClass { on php 5.4 or more`
>
> `class mcpapp_callback_Controller_callback extends mcpBaseModelClass { // on php less or equal 5.3`
>
> `/**`
>
> `*  Ideally this method shuld be used to insert the model code and the other are to be used only as normal`
>
> `*/`
>
> `protected function moduleCore() {`
>
> `/// is empty waith to be implemented`
>
> `echo "<script>alert('imalive!!!');</script>";`
>
> `}`
>
> `}`