```
grammar YW ;

// YW annotation compositions
yw              : (codeBlock)+ ;
codeBlock       : (EOL)* begin (EOL)* (codeBlock | blockAnnotation)* end (EOL)* ;
blockAnnotation : (inputPort | outputPort | call) (EOL)* ;
inputPort      : (in | param) (portAnnotation)* ;
outputPort     : (out | ret)  (portAnnotation)* ;
portAnnotation  : as | uri ;

// YW annotation primitives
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

// YW keywords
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

// YW keyword arguments
blockName       : ID ;
variableName    : ID ;
alias           : ID ;
uriTemplate     : ((scheme) ':')? PATH_TEMPLATE ;
scheme          : 'file' | 'http' ; 

// lexer rules
ID              : [a-zA-Z0-9\_]+ ;
PATH_TEMPLATE   : ID ;
EOL             : [\r\n] ;
WS              : [ \t]+ -> skip ;
```