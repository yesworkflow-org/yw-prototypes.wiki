```
script = {codeBlock} ;
codeBlock = begin, {blockElement}, end ;
blockElement = blockAnnotation | codeBlock;
begin = beginKeyword, blockName ;
end = endKeyword, blockName ;
blockName = identifier ;

blockAnnotation = blockInput | blockOutput ;
blockInput = in | param, {alias} ;
blockOutput = out | return , {alias} ;
in = inKeyword | variableName ;
out = outKeyword | variableName ;
param = paramKeyword | variableName ;
return = returnKeyword | variableName ; 
alias = asKeyword, aliasName;
variableName = identifier;
aliasName = identifier;

identifier = [a-zA-Z0-9\_]* ;

beginKeyword = '@begin' ;
endKeyword = '@end' ; 
inKeyword = '@in' ;
paramKeyword = '@param' ;
returnKeyword = '@return' ;
asKeyword = '@as' ;

```