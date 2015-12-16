```
yw              : (EOL)* (codeBlock)+ ;
codeBlock       : begin (EOL)* (codeBlock | blockAnnotation)* end (EOL)* ;
blockAnnotation : (blockInput | blockOutput | call) (EOL)* ;
blockInput      : (in | param) (portQualifier)* ;
blockOutput     : (out | return)  (portQualifier)* ;
portQualifier   : as | uri ;

begin           : beginKeyword blockName ;
end             : endKeyword blockName ;
in              : inKeyword variableName ;
out             : outKeyword variableName ;
param           : paramKeyword variableName ;
return          : returnKeyword variableName ; 
as              : asKeyword alias ;
uri             : uriKeyword uriTemplate ;
file            : fileKeyword PATH_TEMPLATE ;
call            : callKeyword blockName ;

blockName       : ID ;
variableName    : ID ;
alias           : ID ;
uriTemplate     : ((scheme) ':')? PATH_TEMPLATE ;
scheme          : 'file' | 'http' ; 

asKeyword       : '@as' ;
beginKeyword    : '@begin' ;
callKeyword     : '@call' ;
endKeyword      : '@end' ; 
inKeyword       : '@in' ;
paramKeyword    : '@param' ;
returnKeyword   : '@return' ;
uriKeyword      : '@uri' ;
fileKeyword     : '@file' ;

// lexer rules
ID              : [a-zA-Z0-9\_]+ ;
PATH_TEMPLATE   : (~(WS))+ ;
EOL             : [\r\n] ;
WS              : [ \t]+ -> skip ;
```