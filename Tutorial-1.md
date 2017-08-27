
# Up for a challenge?

*Looking for [part 2]?*

[part 2]:https://github.com/LyamBoylan/Tarpit/wiki/Tutorial-2

## Background

Tarpit uses [Brainfuck]'s classic *tape* as a workspace. Likewise, the tape contains 30000 *cells* each capable of containing an ASCII value between `0` and `255` inclusively. Tape and cell *wrapping* is a mandatory feature. In total, Tarpit uses 15 characters to differentiate between *9 functions* and *3 statements*. Hence, each character can be compressed into a single byte if desired.

## The functions

Symbol|Function|Description
------|--------|-----------
`>`|Move right|Moves the data pointer right by one
`<`|Move left|Moves the data pointer left by one
`\|`|Generate|Generates a random number inside the cell (`0`-`255` inclusively)
`+`|Increase|Increases the cell to a random value between itself and `255`*
`-`|Decrease|Decreases the cell to a random value between `0` and itself*
`.`|Printout|Prints the cell's ASCII value
`,`|Input|Replaces the cell with the complimentary input
`?`|Copy|Puts the cell's value into storage
`!`|Paste|Adds the value inside the storage to the cell

\**If trying to increase or decrease at their respective limits, the cell will wrap over to the opposite limit.(E.g; `255` always becomes `0`)*

## The statements

Symbol|Statement|Description
------|--------|-----------
`[...]`|While|Continuously executes the code if the current cell is not `0`
`(...)`|If|Executes the code if the current cell is not `0`
`{...}`|If not|Executes the code if the current cell is `0`

[Brainfuck]:https://en.wikipedia.org/wiki/Brainfuck

## Hello, World!

The best learning comes from example. In the following tutorial, we'll work our way towards a basic `Hello World` program.

### To increase by one

As you many have noticed, the `+` function can increment not only by `1`, but to any number above the cell's value up to `255`. Hence, trying to increase a cells value by one already poses a challenge. Therefore me must think creatively.

#### Part 1: A thought process

Simply running the function `+` will give us a random positive number (mod `256`). What we need is an algorithm that will map any positive number to `1`).

So far, the only two numbers we can be sure about are `0` and `255`. We can achieve `255` by simply applying `-` to a cell with a value of `0`. So we'll have to work with those.

#### Part 2: Using what we have

First off, the copy `?` and paste `!` functions will come in handy here. Let's add `255` to `255` to see what happens.

    -

*Get the number `255`*

    -?

*Copy it*

    -?!

*Paste it*

What we get is the value `255 + 255 mod 256` = `254`.

Repeating this process one more time (`-?!!`) yields `254`. Therefore, by using the copy and paste functions, we have successfully developed a method to reliably decrease by one!

With that in mind, we now have reliable access to every number from `0` to `255`.

#### Part 3: A small problem

Seemingly, it doesn't look like there is a "pretty" option for getting the value of small numbers. For instance, using this method for `1` looks like this:

    -?!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

Unacceptable! Instead, let's see how a *while loop* can help us.

#### Part 4: Automating

We can use while loops `[...]` to cycle through different scenarios until a given condition is met. In our case, we want to cycle through the numbers until reaching the value of `1`.

We already have the skill set to cycle through the numbers, since we:
 1. Know how to get the maximal value
 2. Know how to decrease reliably by `1`

For this reason, we can construct a program that will do just that:

    -

*Get `255`*

    -?

*Copy value*

    -?[]

*Start while loop*

    -?[!]

*Continuously decrease by `1`*

Currently, our program cycles through all the numbers down to `0`. What we want it to do is stop at `1`, or instead save the value of `1` when it passes, then look it up after.

#### Part 5: A look up table

Since we know `1` is the last number before reaching `0`, we can save every number that our program passes in a list, then simply look at the last value (which should be `1`!).

    ->

*Get `255` and move to the right*

    ->-[]

*Get `255` in second cell and begin while loop*

    ->-[?[>]!]

*Copy cell, move to the next free cell, and paste*

    ->-[?[>]![<]]

*Move back before the first cell*

    ->-[?[>]![<]>?]

*Go to the first cell and copy (`255`)*

    ->-[?[>]![<]>?>!]

*Move to the second cell and paste (decreasing by `1`), then repeat until `0`*

    ->-[?[>]![<]>?>!]>[>]

*After loop, move to the end of list*

    ->-[?[>]![<]>?>!]>[>]<

*Go to the last cell (which is `1`!)*

This not only get's us the value `1` quickly, but also a list of every other number! From here on, we can easily copy `1` and paste it, reliability increasing by `1`. Using similar methods, we can now increase or decrease reliably by any desired number.