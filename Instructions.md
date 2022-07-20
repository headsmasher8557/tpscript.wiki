# Notes
Arguments that do not have parentheses can have spaces.

e.g.: 
```
logtxt foo bar
``` 
outputs `foo bar`.

By the way, just to not get confused, `value` can be **any** type. It can also be a variable.

# Instruction list

## `add (a) (b)`
### Adds two numbers.

## `sub (a) (b)`
### Subtracts `b` from `a`.

## `mul (a) (b)`
### Multiplies `a` by `b`.

## `div (a) (b)`
### Divides `a` by `b`.

## `copy (variable1) (variable2)`
### Deprecated. This can be done by using `set`.
### Sets variable1 to variable2.

## `call (function) (arguments)`
### Calls a Lua function.

## `callset (towrite) (function) (arguments)`
### Calls a Lua function and sets `towrite` to the output.

## `setstr (variable) text`
### Deprecated. This can be done by using `set` and `$space`.
### Sets `variable` to `text`. The `text` string can also have spaces on it.

## `logtxt (variable) text`
### Logs text to the console. Works identically to `setstr`'s `text` argument.

## `setindex (object) (index) value`
### Sets a object's index.

## `setbool (variable) (bool)`
### Deprecated. This can be done by using `set`.
### Sets a variable to a boolean. If bool is true, the variable will be set to true, but if it's anything else it will be set to false.

## `set (variable) (value)`
### Sets a variable to the value.

## `logless (variable)`
### Deprecated. This is an older version of the current `log`. Hence the name.
### Logs a variable to the console.

## `log (value)`
### Logs a value to the console.

## `not (variable)`
### It's what you would expect, the variable is a boolean and this sets that variable to the outputted bool. Equivalent to (not variable) on Lua.

## `equ (variable1) (variable2)`
### It's what you would expect, the variable is a boolean and this sets that variable to the outputted bool. Equivalent to (variable1 == variable2) on Lua.

## `clrenv`
### I don't know why i made this instruction either...

## `cmt`
### Doesn't do anything lol. Use it as a comment i guess.