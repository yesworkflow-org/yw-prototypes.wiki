```
script       : (codeBlock)+ ;
codeBlock    : begin (blockElement)* end ;
begin        : beginKeyword blockName ;
blockName    : ID ;
blockElement : blockAnnotation | codeBlock;
end          : endKeyword blockName ;

blockAnnotation : blockInput | blockOutput ;
blockInput      : (in | param) (alias)? ;
blockOutput     : (out | return)  (alias)? ;
in              : inKeyword | variableName ;
out             : outKeyword | variableName ;
param           : paramKeyword | variableName ;
return          : returnKeyword | variableName ; 
alias           : asKeyword aliasName;
variableName    : ID ;
aliasName       : ID ;


asKeyword     : '@as' ;
beginKeyword  : '@begin' ;
endKeyword    : '@end' ; 
inKeyword     : '@in' ;
paramKeyword  : '@param' ;
returnKeyword : '@return' ;

// lexer rules
ID : [a-zA-Z0-9\_]+ ;
```