# hello welcome to the ymscript wiki i will teach you tips and tricks

## types
there are currently 3 types:

**float / number**
 - written as `[number]f`
 (example: `0f` would be 0)

**string**
 - written as `"text"`, `'text'`, `[[text]]` or `[==[text]==]`
 (example: `"Hello World!"`)

**bool**
 - written as `true` or `false`

## functions
defining functions works differently from regular lua
here is an example:

```
function example(param) {

}
```
calling a function works like regular lua:
```
example("yo")
```

## using functions from the lua environment
even though functions are written differently in ymscript, you can still use lua functions with the `fromenv` instruction
here is an example of it being used:
```
fromenv print("Hello world!")
```
# i hope you enjoyed the tricks and learnt some tips