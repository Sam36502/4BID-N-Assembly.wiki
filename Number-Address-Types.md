## Number Formats
When writing programs, it's often helpful to be able to specify
numbers using different bases. 4nsm supports the following:

| Base | Prefix | Example      |
|------|--------|--------------|
|    2 |   `b`  | `LDA #b0110` |
|    8 |  `o`   | `LDA #o7`    |
|   10 |  None  | `LDA #13`    |
|   16 |  `$`   | `LDA #$F`    |

## Addressing Formats
Some instructions can be used in multiple "addressing modes". This
means that based on the type of argument provided, a different instruction
binary will be used. The modes are:

### Immediate mode
This mode, indicated by prefixing an argument with a `#` means the argument
is "immediate" or "literal" and the literal value of the argument will be
used.

### Addressed mode
This mode, used by default, means that the value of the argument will be taken
from memory and the argument provided is just the address to retrieve the argument from.

Here, there is also the difference between regular addressing and zero-page addressing.
Regular addressing is used for most instructions and requires both arguments -- one to
select the address and one for the page. With one instruction `JMP`, when not jumping to
a literal program line number, it uses zero-page addressing, which means that the two
arguments are actually two addresses on the zero-page (i.e. page 0x0)