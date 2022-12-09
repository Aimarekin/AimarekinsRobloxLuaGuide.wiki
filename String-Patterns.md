# String Patterns
String Patterns are a sequence of characters which represent a pattern to search for on a string. They're the Lua equivalent of [Regular Expressions](https://en.wikipedia.org/wiki/Regular_expression).
***
For example, imagine we have this string:
```lua
"Today I've woken up at 8:30 AM, ate 34 apples and rode my 20-year-old bike."
```
We want to extract all numbers from this string. One way to achieve this would be to loop through every character in the string, check if it's a number and add it to a table if it is. But that's not very practical: we're going to have to write a large amount of a code for a seemingly simple function, the code we make will be hard to reuse and will complicate very easily if we want to extract more complex things. Behold — string patterns come to the rescue!
```lua
local myString = "Today I've woken up at 8:30 AM, ate 34 apples and rode my 20-year-old bike."

for match in string.gmatch(myString, "%d+") do
    print(match)
end
-- 8, 30, 34, 20
```
We've just used the `string.gmatch` function, which returns an iterator of all the matches found in the string provided of the string pattern we give it. The string pattern we've used is `"%d+"`, which means "one or more digits together". Before we analyze our string pattern and see how to make our own, let's see what functions use string patterns in Lua:

<table>
<tr>
<th>Function</th>
<th>Description</th>
<th>Example</th>
</tr>

<tr>
<th>

```lua
string.find(s, pattern, init, plain)
```

</th>
<th>
Finds the first occurrence of the pattern `pattern` within the string `s`, starting at the index `init`, which is 1 by default. If `plain` is true, `pattern` will not be read as a string pattern, but as a normal string. If no match is found, `nil` is returned. If it is, two numbers are returned, representing the index of the beggining and the end of the match.
</th>
<th>

```lua
print(string.find("I'm 34 and 2 months old", "%d", 7))
-- 12, 12

print(string.find("Operation is 100% complete", "100%", 1, true))
-- 14, 17

print(string.find("Operation is 100% complete", "100%"))
-- ERROR: malformed pattern (ends with '%')
```

</th>
</tr>

<tr>
<th>

```lua
string.match(s, pattern, init)
```

</th>
<th>
Functions identically to `string.find()`, but instead returns the actual match instead of it's indexes. Has no `plain` argument. Returns `nil` on no match found.
</th>
<th>

```lua
print(string.match("What if I shipped you 89 pineapples?", "%d+"))
-- 89

print(string.match("Twenty-one", "%d+"))
-- nil
```

</th>
</tr>

<tr>
<th>

```lua
string.gmatch(s, pattern)
```
</th>
<th>
Same as `string.match()`, but instead returns a function you can iterate over to find all the matches of the pattern inside a string. Both `string.find()` and `string.match()` will only report the first occurrence.
```

</th>
<th>

```lua
for m in string.gmatch("I'm 32 and you're 28. My daughter is 4.", "%d+") do
    print(m)
end
-- 32, 28, 4
```

</th>
</tr>

<tr>
<th>

```lua
string.gsub(s:string, pattern:string, replacement:(string|table|function), replacements:number?): string, number
```

</th>
<th>
`gsub`, short for global substitution, returns a copy of the `s` string where every match of `pattern` is replaced by `replacement`, up to a maximum of `replacements` matches. Returns the replaced string and the amount of matches found.
`replacement` can either be:
- A plain string
- A table, where the match will be replaced by the value of the match in the table. If the match is not found in the table, no replacement is done (but the match still counts for the amount of matches found and the `replacements` argument!).
- A function, which will be given the match found, and returns a string to replace by. If it returns nil, no replacement done (but it also still counts).
</th>
<th>

```lua
print(string.gsub("The result of 2+3 is 5.", "%d", "x"))
-- "The result of x+x is x.", 3

local ReplaceBy = {
    ["1"] = "a",
    ["2"] = "b",
    ["3"] = 
}
print(string.gsub("1 2 3 4 5", "%d", {["1"]="a",["2"]="b",["4"]="d"}, 3))
-- "a b 3 4 5", 3

print(string.gsub("The result of 2+3 is 5.", "%d", function(s)
    return tonumber(s)*12
end))
-- "The result of 24+36 is 60.", 3
```

</th>
</tr>

</table>