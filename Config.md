## Init Config
* /app.php - $lnxmcp_phar=>array() 
  He was injected on the config as update of the default config 
### Config folder 
* mcp.setting.php
* mcp.setting.json
* config.\<hostname\>.json
* config.\<env\>.json

 ### Base parameters
 #### Debuggin
  - app.level : loggin level 
  - app.debug (boolean) 
 #### Application 
  - app.def: application tag name 
  - app.PreloadOnly:boolean  true if need the sistem working only on preload config
 #### Path Manager - see [[Folders]]
  - app.path:root folder
  - mcp.path.module   def:$app_path."/mcp_module/",
  - app.path.query    def:$app_path."/App/dbj/",
  - app.path.menus    def:$app_path."/App/mnu/",
  - app.path.tags     def:$app_path."/App/tag/",
  - app.path.module   def:$app_path."/App/mod",
  - app.path.template def:$app_path."/App/tpl/",
  - app.path.config   def:$app_path."/cfg/",

 ### mail cause  
    - app.mail.smtp.host
    - app.mail.smtp.post
    - app.mail.smtp.user
    - app.mail.smtp.pass
    - app.mail.smtp.type
    - app.mail.pop3.host
    - app.mail.pop3.post
    - app.mail.pop3.user
    - app.mail.pop3.pass
    - app.mail.pop3.type
    - app.mail.file.log
    - app.mail.domaine
    - app.mail.from   