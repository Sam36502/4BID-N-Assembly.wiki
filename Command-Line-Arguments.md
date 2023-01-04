## Basic Usage
The assembler takes the following basic arguments:

    4nsm [options] <input file>

The input file is the 4NSM Assembly file to be assembled.

## Debug Flag (`-d`)
Adding `-d` or `--debug` to the options of the program
tells the assembler to display the generated code upon
completed assembly. The output looks like this:

                -- Debug Output --
     ----------------------------------------
      000: 0001 (LDA) 0011 0000  |  01 03 00
      001: 0011 (STA) 1001 1111  |  03 09 0f
      002: 0001 (LDA) 1100 0000  |  01 0c 00
      003: 0011 (STA) 1000 1111  |  03 08 0f
      004: 0001 (LDA) 0000 0000  |  01 00 00
      005: 0011 (STA) 1010 1111  |  03 0a 0f
      006: 0100 (IDC) 0001 0000  |  04 01 00
      007: 1100 (SLP) 0110 0101  |  0c 06 05
      008: 1101 (BNE) 1101 0011  |  0d 0d 03
      009: 0001 (LDA) 0000 0000  |  01 00 00
      010: 0011 (STA) 1000 1111  |  03 08 0f
      011: 0000 (BRK) 0000 0000  |  00 00 00
      012: 1110 (JMP) 0101 0000  |  0e 05 00
     ----------------------------------------
    Program assembled to 'soundtest.4bb'

## Help `-h`
This option is quite literally self-explanatory;
It prints out help on how to use the tool and then exits.

## Output File `-o`
By adding the `-o` or `--outfile`, you can specify where to
write the generated binary to. If it's not set, then the
assembler just defaults to using `a.out`.