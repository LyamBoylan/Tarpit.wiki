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