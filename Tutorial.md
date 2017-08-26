
# Up for a challenge?

### Background

Tarpit uses [Brainfuck]'s classic *tape* as a workspace. Likewise, the tape contains 30000 *cells* each capable of containing an ASCII value between `0` and `255` inclusively. Tape and cell *wrapping* is a mandatory feature. In total, Tarpit uses 15 characters to differentiate between *9 functions* and *3 statements*. Hence, each character can be compressed into a single byte if desired.

### The functions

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

### The statements

Symbol|Statement|Description
------|--------|-----------
`[...]`|While|Continuously executes the code if the current cell is not `0`
`(...)`|If|Executes the code if the current cell is not `0`
`{...}`|If not|Executes the code if the current cell is `0`

[Brainfuck]:https://en.wikipedia.org/wiki/Brainfuck

### Hello, World!

The best learning comes from example. In the following tutorial, we're work our way towards a `Hello World`

$$$$ To increment by one

As you many have noticed, the `+` function can increment not only by `1`, but to any number above the cell's value up to `255`. Hence, trying to increase a cells value by one already poses a challenge. Therefore me must think creatively.

**A thought process**

Simply running the function `+` will give us a random positive number (mod `255`). What we need is an algorithm that will map any positive number to a specific value (though we desire `1` the most).

So far, the only two numbers we can be sure about are `0` and `255`. We can achieve `255` by simply applying `-` to a cell with a value of `0`.