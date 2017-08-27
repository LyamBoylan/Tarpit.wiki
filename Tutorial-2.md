# Part 2

*Continuing from [part 1]*

[part 1]:https://github.com/LyamBoylan/Tarpit/wiki/tutorial-1

#### Part 6: Efficiency

Consider our code we just made:

    ->-[?[>]![<]>?>!]>[>]<

Right now, it saves every single number as a list. Remembering that we only actually needed to find `1`, we can clean this code up a lot.

        ->-[?>[-]!<<?>!]>

This code still gets us `1`, but a lot faster and way more efficiently. The main difference being after each pass it goes one cell to the right (`>>`), resets it to `0` (`[-]`), and then saves our most recent number (`!`).

There's still one more thing we can do to make it run just slightly faster.

        ->+[?>[-]!<<?>!]>

Changing the second `-` to a `+` saves a few microseconds of processing. This is because we don't need to start at `255` to get to `1`, as any positive number will do.

#### Part 7: Expanding to other numbers

Fiddling around with the process we used to get `1` can be used to get other numbers efficiently such as `3`:

    ->-[?>[-]!<<?>!!!]>

However, a quick glance at the [list of constants] tells us that the standard pattern of copy `?` and paste `!` function is much more useful for most of the numbers. Here's an example for the number 32:

**Our most recent method**

    ->+[?>[-]!<<?>!]>?!?!?!?!?!

**Standard 'copy and paste' pattern**

    -?!!!?!!!!!!?!?!!!

As you see, the ladder is much more efficient.

#### Part 8: Assembling the 'Hello World'

From here on, it's pretty much 'pick and paste'. Just pick the ASCII value of the character needed, paste the equivalent code from the [list of constants]; and repeat.

    -?!!!!?!?!?!!!!?!?!!?!!!!.

*H*

    >+[?!]>-!?!!?!!?!!.

*He*

    >-?!!!!!!?!!!!!!?>-!!!..

*Hell*

    >-?!!?!!!?!!!?>-!!!.

*Hello*

    >-?!!!!!!?!?!!!!?!?!!!!!!.

*Hello,*

    >-?!!!?!!!!!!?!?!!!.

*Hello, (space)*

    >-?!!!?!!?!!!!!!?>-!!.

*Hello, W*

    <<<<.

*Hello, Wo (let's use our previous `o`)*

    >>>>>-?!!!!!!?!!!?>-!!!!!?>-!.

*Hello, Wor*

    <<<<<<<<<.

*Hello, Worl*

    >>>>>>>>>>+[?!]>-!?!!?!!?>-!!!.

*Hello, World*

    >-?!!!!!!?!!!!!!?!!!!?!!.

*Hello, World!*

[list of constants]:https://github.com/LyamBoylan/Tarpit/wiki/constants