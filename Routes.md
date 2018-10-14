routes is part of HTTP features

it will be run only if the base [[config]] flag app.PreloadOnly is flase

it will composed on 3 step 

- Step1) Redirect : search on [[Folders]] cfg / PathRewrite.json
         if this specific call is present, proceed to run the specific reader redirect 
- Step2) Search the specific menu by priority order on  [[Folders]] cfg / Pathmenu.json
  - Full name  (like the url with out the host);
  - Main.\<virtual folder\>.\<virtual folder\>.......
  - cat.\<virtual folder step num\>.\<virtual folder\>
  the scope information was mixed form this search 
  and the result will be runned


