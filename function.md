# `needless_return`
https://stackoverflow.com/questions/27961879/why-is-using-return-as-the-last-statement-in-a-function-considered-bad-style

As a lint convention: `Removing the return and semicolon will make the code more rusty.`
- the trailing expression is implicitly `()` if not specified. 
- The value of the whole code block is the value of this last expression.
- apply to function: **No return** is allowed if it is the last line of function body. 
