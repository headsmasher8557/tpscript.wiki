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

## `call (function) (arguments)`
### Calls a Lua function.

## `callset (towrite) (function) (arguments)`
### Calls a Lua function and sets `towrite` to the output.

## `setstr (variable) text`
### This can also be done by using `set` and `$space`, but if you don't want to write way too many `$space`s, you can use this if you want.
### Sets `variable` to `text`. The `text` string can also have spaces on it.

## `logtxt text`
### Logs text to the console. Works identically to `setstr`'s `text` argument.

## `setindex (object) (index) value`
### Sets a object's index.

## `set (variable) (value)`
### Sets a variable to the value.

## `logless (variable)`
### This is an older version of the current `log`. Might be useful if `log` does not work as expected.
### Logs a variable to the console.

## `log (value)`
### Logs a value to the console.

## `not (variable)`
### It's what you would expect, the variable is a boolean and this sets that variable to the outputted bool. Equivalent to (not variable) on Lua.

## `equ (variable1) (variable2)`
### It's what you would expect, the variable is a boolean and this sets that variable to the outputted bool. Equivalent to (variable1 == variable2) on Lua.

## `grt (variable1) (variable2)`
### It's what you would expect, the variable is a boolean and this sets that variable to the outputted bool. Equivalent to (variable1 > variable2) on Lua.

## `les (variable1) (variable2)`
### It's what you would expect, the variable is a boolean and this sets that variable to the outputted bool. Equivalent to (variable1 < variable2) on Lua.

## `len (writeto) (string)`
### Gets the length of a string. The `string` argument will be converted to a string if it isn't one already.

## `chk (writeto) (type) (variable1) (variable2)`
### Basically all comparison instructions in one.
### All possible types are: `$equ` `(a == b)`, `$grt` `(a > b)`, `$lss` `(a < b)`, `$egrt` `(a >= b)` and `$elss` `(a <= b)`.

## `clrenv`
### I don't know why i made this instruction either...

## `cmt`
### Doesn't do anything lol. Use it as a comment i guess.

## `jmp label`
### Jumps to the label. (Labels are set using "::label", see example script on [README.md](https://github.com/headsmasher8557/tpscript/blob/main/README.md))

## `jmpif (boolean) label`
### Acts the same as `jmp`, but it only jumps if `boolean` is true.

# Deprecated instruction list

These instructions are not being supported anymore. Use these if you want an alternative for whatever reason.

## `copy (variable1) (variable2)`
### Deprecated. This can be done by using `set`.
### Copies variable1's value to variable2.

## `setbool (variable) (bool)`
### Deprecated. This can be done by using `set`.
### Sets a variable to a boolean. If bool is true, the variable will be set to true, but if it's anything else it will be set to false.