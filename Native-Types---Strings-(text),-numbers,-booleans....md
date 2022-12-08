Native Types - Strings (text), numbers, booleans...
---
Native types are the kinds of values that Lua gives us by default. A kind of value is, for example, a number, a piece text (which in programming we call strings), or a boolean (true and false). The main ones are nil, number, string, function, userdata and table.
***
Up until now, we've been using Lua's native types without knowing them. A type is a kind of value: for example, numbers and strings (which, remember, in programming means "text") are two different types. Each type is created in your code, internally stored and operated with differently. For example, you can multiply two numbers by each other, but you can't multiply two strings! Every value in Lua has a type. A **native** type is a type that the programming language (Lua) gives us by default. In Roblox Lua, there are more types — for example, a Part, a Player, a Model... But these aren't *native* types!

You'll understand as we explain each type in detail:
## Strings (Text)
A string is, in programming terms, a piece of text. Whenever we want to show text in Lua, we use a string. A string is declared (created) by putting your text between two quotes (either double, `"text"`; or single `'text'`). You can also declare a string in a "special mode" with two blockquotes, `[[like this]]`. This special mode will create a multi-line raw string, which means you can make it span several lines and string escapes won't apply (we will see these later).

The easiest example, and one you've seen already is with print:
```lua
print("Hello World!")
```
Here, `"Hello World!"` is a string. If you want to show a piece of text to the user, you'll be using a string!

Often, you will want your strings to show information that might change, and not just a static piece of text. For this, you use string concatenation (which just means putting strings together).
```lua
local result = 30 + 12
print("The result of the sum is " .. result .. "!")
-- The result of the sum is 42!
```
Here, we have concatenated three values together:
1. The string `"The result of the sum is "`
2. The value of the variable `result`, which is a number: `42`
3. The string `"!"`

This results in a string joining all these three values. To use string concatenation, just put the values next to each other with two periods (`..`,not `:`) in between. Be careful — never sum (`+`) two strings together! In some languages, concatenation is the same as a sum. In Lua it is not, so always use `..` between strings!
```lua
-- This is valid!
print("Hi " .. "Robert!")

-- This is not valid.
print("Hi " "Robert!")

-- This is not valid.
print("Hi " + "Robert!")
```

## Numbers
A number is, you guessed it: a number! In some languages, numbers can have many different types: integers, doubles, floats... In Lua every number is simply a number, so no need to worry about that!

Declaring a number is as easy as typing it out. If you want to do math on a number, you put the two numbers together, separated by a mathematical operator. Since you're using a computer, operators might look different from how you'd write these operations by hand. Don't worry — you'll learn them very quickly. The list of mathematical operators you can use is below:

|Operator|Name          |Example     |
|--------|--------------|------------|
|+       |Addition      |`5 + 5 = 10`|
|-       |Subtraction   |`8 - 5 = 3` |
|*       |Multiplication|`4 * 3 = 12`|
|/       |Division      |`6 / 2 = 3` |
|^       |Exponentiation|`3 ^ 3 = 27`|
|%       |Modulo        |`13 % 5 = 3`|

You probably already know all of these operators, except modulo. A division is the same as a fraction, exponentiation is a number multiplied by itself n times, and modulo is the remainder of the whole division of the two numbers. So for example, `13 % 5` equals 3 because the whole division of `13 / 5` is 2, and the remainder is 3. Below is a visual demonstration of what the modulo is when dividing by hand:

![Demonstration of the modulo operator: when dividing by hand, the remainder before starting to divide into decimals is the modulo. In the 13 divided by 5 example, the modulo is 3.](https://raw.githubusercontent.com/Aimarekin/AimarekinsRobloxLuaGuide/main/cdn/modulo_demonstration.svg)

There are more operations which aren't in this list: for example, square roots or logarithms. This is because these do not have an operator as they are less common or more difficult to transcribe, so they are done by functions instead. These functions are stored under the `math` global. You will find them under the [/math-library](`math` library tutorial).

All numbers in Lua are real numbers (including infinity). This means there's no complex numbers like the imaginary square root of -1. There's whole numbers and decimals — irrationals (numbers with an infinite amount of decimals) or numbers with a lot of decimals are automatically rounded to an amount manageable by the computer. This means you might encounter precision errors when dealing with a lot of decimals. In game development this usually doesn't have much of an effect, but have it in mind if you're doing anything that needs special care!

Infinity is also a number in Lua. You may access it under the `math` global as `math.huge`:
```lua
print(math.huge)  -- inf
print(-math.huge) -- -inf

-- Dividing by 0 will result in inf
print(6/0) -- inf
```
Infinity behaves in Lua just like in normal mathematics:
```lua
print(5 + math.huge) -- inf
print(5 - math.huge) -- -inf
print(2 * math.huge) -- inf
print(math.huge * math.huge) -- inf
```
There's also one special case: `NaN`, which stands for "Not a Number". You'll get NaN whenever you try to do an impossible calculation:
```lua
print(0/0) -- nan
print(0%0) -- nan
print(math.huge - math.huge) -- nan

-- Operating with NaN always results in NaN
print(0/0 + 6) -- nan
```
It's worth noting that NaN is curiously not equal to itself. Because any other number is equal to itself, you'll know it's NaN if it doesn't equal itself:
```lua
local myNumber = 0/0

print(myNumber)
if myNumber == myNumber then
    print("Not NaN!")
else
    print("Is NaN!")
end

-- nan
-- Is NaN!
```

## Booleans
A boolean is a switch, that can be on or off. It's either `true` or `false`. These two are keywords through which you can access both booleans:
```lua
print(true)
print(false)
```
Booleans can be useful when you're storing a state or configuring something. Every comparison in Lua results in a boolean:
```lua
print(8 == 8) -- true
print(8 ~= 8) -- false
print(not (7 > 6)) -- false, because 7 > 6 returns true and the not flips it to false.
```
Under the hood, every value in Lua can be forced into a boolean. All values evaluate to the boolean `true`, except for `nil` and `false`, which evaluate to `false`. Values are forced into booleans under the hood in if conditions:
```lua
if 6 and 8 then -- "6 and 8" actually returns 8. 8 evaluates to true!
    print("First condition met!")
end

if 0 then -- 0 evaluates to true
    print("Second condition met!")
end

if nil and 8 then -- "nil and 8" actually returns nil. nil evaluates to false!
    print("Third condition won't be met.") -- This won't be printed
end
```
If you want to force a value to become a boolean, you can do `not not value`. The first not will convert it into the opposite boolean, and the second will flip it back to what it actually evaluates to.
```lua
print(not not 0)    -- true
print(not not "hi") -- true
print(not not nil)  -- false
```
You can not do any math operations or concatenations with booleans. If you want to concatenate a boolean to a string, you will have to convert it to a string first:
```lua
print("This boolean is " .. tostring(false))
-- This boolean is false
```

## nil
`nil` is a special type: it's similar to boolean, but it doesn't switch on and off. It has only one state, and that is `nil`. It's meant to represent the nothingness, the void. In other languages, it's also called `null`, `undefined` or `None`. In other languages, you might find two nils instead, representing nothing and undefined. But in Lua these two concepts are the same, so there is only `nil`

`nil` is often used to signify that something is missing because it's not set yet, doesn't apply or hasn't been specified. For example, if you try to find an object that doesn't exist with `:FindFirstChild()`, you'll get `nil`. Accessing a variable that doesn't exist returns nil. Initialising a variable but not giving it a value makes it be nil. Accessing a member of a table that doesn't exist will result in `nil`.
```lua
print(workspace:FindFirstChild("ObjectThatDoesntExist")) -- nil

print(VariableThatDoesntExist) -- nil

local myVal
print(myVal) -- nil

local myTable = {}
print(myTable.MemberThatDoesntExist) -- nil
```

It's worth noting that `nil` doesn't have any members. Because accessing a variable that doesn't exist returns `nil`, we might see this if we make a typo:
```lua
print(gaem.Players.LocalPlayer)
-- Error:1: attempt to index nil with 'Players'
```
This is because we've mistyped `game` as `gaem`. Because `gaem` doesn't exist, we get `nil`. And `nil` doesn't have an index called `Players`, causing the error.