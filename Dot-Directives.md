Dot-directives are used to use extra features of the
assembler which don't actually turn into instructions,
but aid the user with handy features.

## `.def`
This directive gives a number a name. It's great for
helping remember variable names or define constants.
The syntax is as follows:

    .def <name> <value>

After it's been defined, using `<name>` in the program
will substitute it for whatever you defined as the `<value>`

There are also some default definitions that come included
in the assembler that mostly correspond to F-page addresses
for ease of use and readability:
| Name       | Value |
|------------|-------|
| `_0page`   | 0     |
| `_fpage`   | 15    |
| `_p1_dpad` | 0     |
| `_p1_btns` | 1     |
| `_p2_dpad` | 2     |
| `_p2_btns` | 3     |
| `_scr_x`   | 4     |
| `_scr_y`   | 5     |
| `_scr_val` | 6     |
| `_scr_opt` | 7     |
| `_snd_vol` | 8     |
| `_snd_ptc` | 9     |
| `_snd_opt` | 10    |
| `_rand`    | 11    |
| `_dsk_h`   | 12    |
| `_dsk_m`   | 13    |
| `_dsk_l`   | 14    |
| `_dsk_val` | 15    |


## `.label`
This directive defines a variable that holds the current line number.
It's purpose is to be used with literal jumps. Here's its syntax:

    .label <name>

And here's an example of an infinite loop:

    .label loop
        JMP #loop

## `.ebr`
This directive, short for "End Branch", tells the assembler that
you've closed a `BNE` branch and it will automatically set the
instructions second argument to the number of instructions between
the `BNE` and the `.ebf`. This helps reduce incorrect branch-length
bugs which occur when you add/remove instructions in a branch and
forget to update the accompanying `BNE` instruction.

Example:

    BNE    #$F
      LDA  #1
      STA  var  _0page
    .ebr

In this example, the assembler will wait until it sees the `.ebr` and
then retroactively set the `BNE`'s second argument to `2`.