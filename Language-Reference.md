```
grammar YW ;

yw              : (codeBlock)+ ;
codeBlock       : (EOL)* begin (EOL)* (codeBlock | blockAnnotation)* end (EOL)* ;
blockAnnotation : (blockInput | blockOutput | call) (EOL)* ;
blockInput      : (in | param) (portQualifier)* ;
blockOutput     : (out | ret)  (portQualifier)* ;
portQualifier   : as | uri ;

begin           : beginKeyword blockName ;
end             : endKeyword blockName ;
in              : inKeyword variableName ;
out             : outKeyword variableName ;
param           : paramKeyword variableName ;
ret             : returnKeyword variableName ; 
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
outKeyword      : '@out' ;
paramKeyword    : '@param' ;
returnKeyword   : '@return' ;
uriKeyword      : '@uri' ;
fileKeyword     : '@file' ;

// lexer rules
ID              : [a-zA-Z0-9\_]+ ;
PATH_TEMPLATE   : ID ;
EOL             : [\r\n] ;
WS              : [ \t]+ -> skip ;
```