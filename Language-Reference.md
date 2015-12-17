```
// YW annotation compositions
yw              : (programBlock)+ ;
programBlock    : (LINE_END)* begin (LINE_END)* (programBlock | blockAnnotation)* end (LINE_END)* ;
blockAnnotation : (inputPort | outputPort | call) (LINE_END)* ;
inputPort       : (in | param) (portAnnotation)* ;
outputPort      : (out | return)  (portAnnotation)* ;
portAnnotation  : as | uri ;

// YW annotation primitives
as              : asKeyword alias ;
begin           : beginKeyword blockName ;
call            : callKeyword blockName ;
end             : endKeyword blockName ;
file            : fileKeyword PATH_TEMPLATE ;
in              : inKeyword variableName ;
out             : outKeyword variableName ;
param           : paramKeyword variableName ;
return          : returnKeyword variableName ; 
uri             : uriKeyword uriTemplate ;

// YW keywords
asKeyword       : '@as' ;
beginKeyword    : '@begin' ;
callKeyword     : '@call' ;
endKeyword      : '@end' ; 
inKeyword       : '@in' ;
paramKeyword    : '@param' ;
returnKeyword   : '@return' ;
uriKeyword      : '@uri' ;
fileKeyword     : '@file' ;

// YW annotation arguments
alias           : ID ;
blockName       : ID ;
scheme          : 'file' | 'http' ; 
uriTemplate     : ((scheme) ':')? PATH_TEMPLATE ;
variableName    : ID ;

// lexer rules
ID              : [a-zA-Z0-9\_]+ ;
PATH_TEMPLATE   : (~(WS))+ ;
LINE_END        : [\r\n] ;
WS              : [ \t]+ -> skip ;
```