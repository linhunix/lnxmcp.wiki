Common is a Global enviromnet but only realtime:

> lnxmcp()->updateCommonByEnv(force=false);

update the env ($_POST,$_GET,$_REQUEST) in Common vars

> lnxmcp()->RemCommon();

dump with web rem "<!-- !-->" tag the array of common ;

> lnxmcp()->GetCommon(<var name>);

get data from common vars if null all

> lnxmcp()->SetCommon(<var name>,<var value>);

set data on common vars 