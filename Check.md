Check or lnxmcpChk().
is a standalone, indipendent test suite
based on lnxmcp logic.

- by cli 
> cli.sh lnxmcp-chk \<my test stuite\>

- by web
> mioserver/webcheck.php?chk=\<my test suite\>

- by code 
> lnxmcpChk(\<my testsuite\>);

the lib is on mcp_modules (is not primary library )

and the test need to be include in mcp_test

any test is a json with this specific arguments :

- mcp_include_libs : libs to include before test 
- mcp_include_class : class to include before test 
