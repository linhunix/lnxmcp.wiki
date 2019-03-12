[https://github.com/linhunix/lnxmcp/tree/3.4.0/mcp_example](for more example on code 3.4.0)


**your_file.php**

`<? /*LNXMCP-INIT*/ if (function_exists("lnxmcp")==false){ include $_SERVER["DOCUMENT_ROOT"]."/app.php" ; }; lnxmcp()->imhere(); /*LNXMCP-END*/ ?>`

your code ...... or your html content 

`<? lnxmcp()->showblock("callback"); ?>`

**Folder: App\tpl\callback\Block\callbackBlock.inc.php**

`<div><?=$scopeOut["return"]; ?>by my block</div>`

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
> ` $this->argOut="HelloWord";`
>
> `}`
>
> `}`


**Log file**
> [MyApp][1545390348][2018-12-21 11:05:52][25]:MCP>>showBlock>>callback
>
> [MyApp][1545390348][2018-12-21 11:05:52][25]:MCP>>MyApp>>controller>>callback
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:WorkingArea:statmentModule
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:WorkingArea:moduleCaller
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:WorkingArea:initModule
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:app.Controller.callback
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:WorkingArea:loadModule
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:status:[]\\MyApp\\callback\\Controller\\callbackController IS NOT PRESENT - NEED TO BE LOAD
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:status:[]\MyApp//App/mod/MyApp/callback/autoload.php file not exist!
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:status:[1]\MyApp//App/mod/callback/Controller/callbackController.php
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:status:[1]mcpapp_callback_Controller_callback IS A CLASS - NOT NEED ALREADY LOAD
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:WorkingArea:initModule
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:status:[1]load class mcpapp_callback_Controller_callback
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:Only variables should be passed by reference[phar://MyApp/mcp/lnxmcp.phar/mcp/Mcp/Component/mcpCoreClass.php] [2]
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:Config tag:app.Controller.callback Loaded
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:status:[1]app.Controller.callback ScopeOut is set!
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:status:[1]app.Controller.callback OK DONE
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:WorkingArea:executeModule:checkDependency
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:WorkingArea:executeModule:run
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:status:[1]moduleCaller has return and cfg
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:R:4
>
> [MyApp][1545390348][2018-12-21 11:05:52][25]:MCP>>MyApp>>block>>callback
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:WorkingArea:statmentModule
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:WorkingArea:moduleLoader
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:WorkingArea:loadModule
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:status:[]\\MyApp\\callback\\Block\\callbackBlock IS NOT PRESENT - NEED TO BE LOAD
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:status:[]\MyApp//App/tpl//MyApp/callback/autoload.php file not exist!
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:status:[1]load std file \\MyApp//App/tpl//callback/Block/callbackBlock.inc.php
>

> [MyApp][1545390348][2018-12-21 11:05:52][25]:Undefined variable: scope[\\MyApp\\App\\tpl\\callback\\Block\\callbackBlock.inc.php] [19]
>
> [MyApp][1545390348][2018-12-21 11:05:52][1]:status:[]\\MyApp\\callback\\Block\\callbackBlock IS NOT PRESENT - NEED TO BE LOAD
>